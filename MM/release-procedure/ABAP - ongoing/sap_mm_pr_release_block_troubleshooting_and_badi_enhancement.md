# SAP S/4HANA MM – Enforcing Unreleased PR Block in ME21N (ABAP Root Cause Analysis & BAdI Enhancement)

---

## 1. Business & Technical Purpose
In standard SAP Materials Management (MM), a Purchase Requisition (PR) subject to a **Release Procedure with Classification (Class Type 032)** should be blocked from conversion into a Purchase Order (PO) while its release indicator is in a blocked state (`EBAN-FRGKZ = X`, `T161S-FRBST = ' '`).

While automatic PO generation in transaction **`ME59N`** strictly respects the database release flag (`EBAN-FRGRL = 'X'`) and blocks unreleased requisitions, manual adoption of an unreleased PR in Enjoy transaction **`ME21N`** can bypass standard message **`06 055`** (*"Requisition & item & not released for ordering"*) due to object-level release state buffering in function group `MEREQ` (`LMEREQF10`).

This repository documents:
1. **Standard Customizing & Database Verification:** Confirming that `SPRO`, `EBAN`, `T161S`, `T160M` (`OME0`), and user parameter `MSV = 00` (`SU3`) are properly maintained.
2. **ABAP Debugging & Where-Used Root Cause Analysis:** Tracing why `ME21N` bypasses message `06 055` using `SE38`, the ABAP Debugger (`/h`), and `SE11` (`T161S`).
3. **Custom BAdI Enhancement (`ME_PROCESS_PO_CUST`):** Implementing a clean, upgrade-safe validation in transaction `SE19` (method `PROCESS_ITEM`) to enforce hard error `06 055` in `ME21N`.

---

## 2. Prerequisite Customizing & Database State Verification
Before investigating the ABAP layer, the following standard MM settings were verified as 100% active:
* **Table `EBAN` (`SE16N`):** Unreleased Purchase Requisition holds `FRGGR = Z1`, `FRGST = S1`, `FRGKZ = X` (*Blocked*), `BANPR = 03` (*In release*), `FRGRL = X` (*Subject to release*), and `GSFRG = X` (*Overall release*).
* **Table `T161S` (*Release Indicators*):** Release Indicator `X` (*BLOCKED*) has checkbox `FRBST` (*Released for issue of PO*) unchecked (`' '`).
* **Table `T160M` (`OME0` – *System Messages*) & `SU3`:** Message `00 / 06 / 055` is set to Category **`E` (Error)**, and user parameter **`MSV = 00`** is active in the user profile.
* **Control Test in `ME59N`:** Automatic PO creation blocks the unreleased PR as expected, confirming that the classification and release strategy customizing in `SPRO` is valid.

---

## 3. ABAP Root Cause Analysis & Debugging (`SE38`, `/h`, `SE11`)

### 3.1 Object Buffer Inspection in Include `LMEREQF10` (`SE38`)
* **Transaction:** `SE38`
* **Include:** `LMEREQF10` (Method `if_purchase_requisition_item~get_data`)
* **Action:** Set a session breakpoint at line 32 (`IF my_state->header->my_state->header-gsfrg NE space.`).

> **System Logic:** When `ME21N` reads PR item data via `if_purchase_requisition_item~get_data`, it initially populates `re_data = my_state->item` from database table `EBAN` (where `FRGKZ = 'X'`). However, at line 50, the statement `MOVE-CORRESPONDING ls_rel_data TO re_data` overwrites the release fields in memory with the runtime object `l_state` (`cl_release_state_mm`). If `l_state` is not initialized in the current context, `ls_rel_data-frgkz` is blank and clears `re_data-frgkz` in memory.

![SE38 Include LMEREQF10 Inspection](screenshots/1.png)

### 3.2 Dynamic Message & Source Code Breakpoints in ABAP Debugger (`/h`)
* **Transaction:** `ME21N` $\rightarrow$ command `/h`
* **Action:** Activate debugging prior to adopting the Purchase Requisition item and configure breakpoints on the **Break./Watchpoints** tab.

1. Verify that the Session Breakpoint at `INCL=LMEREQF10(32) / PRG=SAPLMEREQ` is active.

   ![Debugger Session Breakpoint](screenshots/2.png)

2. Create a dynamic **Message Breakpoint** for Message ID `06`, Message Number `055`, and Message Type `E`.

   ![Debugger Message Breakpoint Type E](screenshots/3.png)

3. Remove the `MSGTYP` restriction (`MSGID=06 / MSGNO=055 / MSGTYP=`) so the debugger catches message `06 055` regardless of whether it is raised as an Error (`E`), Warning (`W`), or Status (`S`) message.

   ![Debugger Message Breakpoint All Types](screenshots/4.png)

4. Press **Continue (`F8`)** to execute PO item adoption.

   ![Debugger Continue Execution](screenshots/5.png)

### 3.3 Result in `ME21N` (Silent Bypass of Message `06 055`)
* **Transaction:** `ME21N`
* **Reference PR:** `10001132`, Item `10`
* **Observation:** The debugger does not stop at message `06 055`, and `ME21N` adopts the unreleased PR into item 10 with only standard pricing/delivery warnings (yellow triangle), proving that standard code never reaches the `06 055` message call.

![ME21N Adopting Unreleased PR Without Error 06 055](screenshots/6.png)

### 3.4 Where-Used Analysis of Table `T161S` (`SE11`)
To identify every standard program that evaluates the *Released for issue of PO* flag (`T161S-FRBST`):

1. Open transaction **`SE11`**, display database table **`T161S`**, and verify key field `FRBST` (*Indicator: Released for Issue of Purchase Order*).

   ![SE11 Table T161S Definition](screenshots/7.png)

2. Execute **Where-Used List (`Ctrl + Shift + F3`)** for table `T161S`. The system returns only 4 hits across the entire system: `MM06EF0R_REFRESH_TABLES`, `MM06EFET_ETT_FUELLEN`, `MM06ETOP_GLOBAL_DATA`, and `VBEPDATA`.

   ![SE11 Where-Used List for T161S](screenshots/8.png)

3. Expand the code occurrences:
   * **`MM06EFET_ETT_FUELLEN` (Lines 137–143):** Executes `SELECT SINGLE * FROM t161s WHERE frgkz EQ eban-frgkz` and checks `IF t161s-frbst NE 'X'`.
   * **`MM06EFBA_BAT_PRUEFEN` (via `MM06ETOP_GLOBAL_DATA`):** Sets return code `retco = '2'` when `t161s-frbst NE 'X'`, which in `FORM get_returncode` is hardcoded as a status message (`MESSAGE s055(06) WITH eket-banfn eket-bnfpo`) rather than a customizable error from `T160M`.

   ![Where-Used Code Occurrences for T161S](screenshots/9.png)

---

## 4. Implementing Hard Block via BAdI `ME_PROCESS_PO_CUST` (`SE19`)

To guarantee that `ME21N` and `ME22N` always validate the actual database release state of a referenced Purchase Requisition and raise hard error **`06 055`**, a custom implementation of Classic BAdI **`ME_PROCESS_PO_CUST`** is created.

### 4.1 Create BAdI Implementation in `SE19`
* **Transaction:** `SE19`
* **Section:** *Create Implementation* $\rightarrow$ Select **Classic BAdI**
* **BAdI Name:** `ME_PROCESS_PO_CUST`

![SE19 BAdI Builder Initial Screen](screenshots/10.png)

> **Note on Customer Namespace (`Z*` / `Y*`):** When naming the BAdI implementation or Enhancement Implementation, always use the customer namespace prefix `Z` or `Y` (e.g., `Z_PR_BLOCK_PO`). Attempting to create a local `$TMP` object without a `Z`/`Y` prefix triggers error *"Test objects cannot be created in foreign namespaces"*.

![SE19 Foreign Namespace Error](screenshots/11.png)

### 4.2 Create Enhancement Implementation Container
1. In the **Select or Create Enhancement Implementation** dialog, click the **Create Enhancement Implementation** icon (blank page icon in the bottom-right corner).
2. Create your own container (e.g., `Z_EI_PR_BLOCK_PO`) assigned to package `$TMP` (*Local Object*) and confirm.

![SE19 Select or Create Enhancement Implementation](screenshots/12.png)

### 4.3 Open Method `IF_EX_ME_PROCESS_PO_CUST~PROCESS_ITEM`
1. Inside the BAdI implementation (`Z_PR_BLOCK_PO`), navigate to the **Interface** tab, where SAP generates implementing class `ZCL_IM___PR_BLOCK_PO`.
2. Ensure you select method **`PROCESS_ITEM`** (rather than `FIELDSELECTION_ITEM`).

   ![Class Builder Method Navigation](screenshots/13.png)

3. Double-click **`PROCESS_ITEM`** to open the ABAP source code editor for `IF_EX_ME_PROCESS_PO_CUST~PROCESS_ITEM`.

   ![Class Builder PROCESS_ITEM Editor](screenshots/14.png)

### 4.4 ABAP Validation Code
Insert the following ABAP logic inside `METHOD if_ex_me_process_po_cust~process_item`. The code reads the PR number (`BANFN`) and item (`BNFPO`) from the PO line, queries the real-time release indicator (`FRGKZ`) from database table `EBAN`, checks `T161S-FRBST`, and forces error message **`06 055`** while invalidating the PO item:

```abap
METHOD if_ex_me_process_po_cust~process_item.

  DATA: ls_item  TYPE mepoitem,
        ls_eban  TYPE eban,
        ls_t161s TYPE t161s.

  INCLUDE mm_messages_mac.

  ls_item = im_item->get_data( ).

  IF ls_item-banfn IS NOT INITIAL.
    SELECT SINGLE * FROM eban INTO ls_eban
      WHERE banfn = ls_item-banfn
        AND bnfpo = ls_item-bnfpo.

    IF sy-subrc = 0 AND ls_eban-frgkz IS NOT INITIAL.
      SELECT SINGLE * FROM t161s INTO ls_t161s
        WHERE frgkz = ls_eban-frgkz.

      IF sy-subrc <> 0 OR ls_t161s-frbst <> 'X'.
        mmpur_message_forced 'E' '06' '055' ls_item-banfn ls_item-bnfpo '' ''.
        im_item->invalidate( ).
      ENDIF.
    ENDIF.
  ENDIF.

ENDMETHOD.
```

### 4.5 Activate Implementing Class and BAdI Implementation
1. Click **Activate (`Ctrl + F3`)** inside the Class Builder. In the **Inactive Objects** popup, select **all** generated methods of class `ZCL_IM___PR_BLOCK_PO` so that no unimplemented method warnings remain, and confirm.

   ![Activate All Class Methods](screenshots/15.png)

2. Verify that `IF_EX_ME_PROCESS_PO_CUST~PROCESS_ITEM` shows status **`active`** and message *Active object generated* appears at the bottom.

   ![Active ABAP Code in PROCESS_ITEM](screenshots/16.png)

3. Press **Back (`F3`)** to return to the `SE19` implementation header screen (`Z_PR_BLOCK_PO`) and click **Activate Business Add-In Implementation (`Ctrl + F3`)** so the runtime status changes to **Implementation is called**.

   ![Activate BAdI Implementation in SE19](screenshots/17.png)

---

## 5. Summary of Technical Findings
| Layer / Component | Object / Transaction | Behavior |
| :--- | :--- | :--- |
| **MM Customizing** | `SPRO` / `CT04` / `CL02` | Release Group `Z1`, Strategy `S1`, Indicator `X` (`FRBST = ' '`) properly set. |
| **System Messages** | `OME0` (`T160M`) & `SU3` | `00 06 055` configured as `E` (Error) with user parameter `MSV = 00`. |
| **Automatic PO (`ME59N`)** | `RM06BB30` | Correctly blocks unreleased PRs based on database field `EBAN-FRGRL = 'X'`. |
| **Manual PO (`ME21N`)** | `LMEREQF10` / `MM06EFBA` | Bypasses `06 055` due to runtime release state buffer (`ls_rel_data`) / `s055(06)`. |
| **BAdI Fix (`SE19`)** | `ME_PROCESS_PO_CUST` | Directly validates `EBAN-FRGKZ` & `T161S-FRBST` in `PROCESS_ITEM` and forces Error `06 055`. |