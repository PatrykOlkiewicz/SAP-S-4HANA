# Automated Backflush in Production Order Confirmation (SAP S/4HANA)

---

## 1. Business Purpose

This repository documents an end-to-end **Backflush** scenario in SAP S/4HANA (Plant `KE01`, Controlling Area `POKE`, Order Type `PP01`). Backflushing automates component consumption by posting Goods Issue (Movement Type **`261`**) in the background at the exact moment a production operation is confirmed in **`CO11N`**, eliminating manual `MIGO` withdrawals for high-volume or shop-floor components. Combined with Automatic Goods Receipt (Movement Type **`101`**), a single confirmation simultaneously consumes raw materials and posts finished goods into unrestricted stock.

---

## 2. System Decision Logic

During production order creation (`CO01`) and confirmation (`CO11N`), SAP S/4HANA evaluates the following logic to execute automated goods movements:

1. **Backflush Indicator Determination:** The system checks the **Backflush** indicator in the component's Material Master (`MRP 2` view), the Work Center, and the Routing/BOM. When set to `1` (*Always backflush*), the `Backfl.` flag is automatically copied onto the production order component list.
2. **BOM & Production Version Resolution:** In SAP S/4HANA, a valid **Production Version (`C223`)** is mandatory for `CO01` to explode the Bill of Material (`CS01`) and pull the backflush-relevant components into the order.
3. **Confirmation Trigger (`CO11N`):** Upon saving the time ticket confirmation for Operation `0010`, SAP calculates proportional component quantities based on the confirmed yield and posts Movement Type **`261`** (Goods Issue to Order) alongside Movement Type **`101`** (Automatic Goods Receipt of the finished product).
4. **Error Fallback (`COGI`):** If any automatic movement fails during confirmation (e.g., missing storage location, insufficient stock, or G/L account restriction), the confirmation itself is saved with message `RU110`, and the failed goods movements are routed to **`COGI`** for postprocessing.

---

## 3. Prerequisites & Master Data (MM01 / MM02)

### 3.1 Material Master Setup & Eligible Material Types

The **Backflush** indicator is maintained in the **`MRP 2`** view (`MM01` / `MM02`):

- **`Backflush` = `1` (Always backflush)** — assigned to components consumed during production (`BLOCKS F096` and `BLOCKS F096B`).
- **`Prod. Stor. Location`** — maintained on both components and the finished product so `CO11N` automatically populates the storage location (`Loc.`) for `261` and `101` movements.

**Material Types & Backflush Applicability:**

| Material Type | Description | Backflush Usage in Standard Customizing |
| :--- | :--- | :--- |
| **`ROH`** | Raw Material | **Primary use case** — `MRP 2` Backflush indicator enabled (`1`) for automatic `261` consumption. |
| **`HALB`** | Semifinished Product | **Supported** — used when a semifinished assembly is consumed as a component in a higher-level BOM. |
| **`VERP`** | Packaging Material | **Supported** — commonly backflushed automatically upon final confirmation/packing. |
| **`HIBE`** | Operating Supplies | **Supported** — applicable for measurable production consumables maintained in BOMs. |
| **`ERSA`** | Spare Parts | **Supported** — can be backflushed if assigned as BOM components in production/refurbishment orders. |
| **`FERT`** | Finished Product | **Not backflushed as top-level output** — received via `101` rather than issued via `261` (and restricted in basic setups where MRP component consumption is not used on `FERT`). Left blank on `BLOCKS F096FER2`; only applicable if a `FERT` acts as a sub-component inside another BOM. |

> **Finished Product Prerequisites (`BLOCKS F096FER2` — `FERT`):** Ensure the **Work Scheduling** view and **Accounting 1** view (with active Material Ledger and valid Valuation Class, e.g., `7920`) are maintained, and that `OMS2` has both **Quantity Updating** and **Value Updating** active for Plant `KE01` before creating the material.

---

## 4. Core Customizing Configuration

### 4.1 Controlling Area — Order Management (`OKKP`)

Production orders act as cost collectors and require active Order Management in the Controlling Area.

- **Path / T-Code:** `OKKP` → Select Controlling Area **`POKE`** → **Activate components/control indicators**
- **Key Parameter:** Set **`Order Management` = `1` (Component active)**

![OKKP Order Management](screenshots/1.png)

---

### 4.2 Order Type-Dependent Parameters (`OPL8`)

Defines planning, BOM explosion, routing selection, and costing defaults for Plant `KE01` and Order Type `PP01`.

- **Key Settings:** Production Version selection enabled, Routing selection set to optional / automatic operation generation (paired with default operation `0010` in `OPJG`), and costing/settlement parameters assigned.

![OPL8 Order Type-Dependent Parameters](screenshots/2.png)

---

### 4.3 Parameters for Order Confirmation (`OPK4`)

Controls how `CO11N` handles confirmations, automatic goods movements, and error logs for Plant **`KE01`** and Order Type **`PP01`**.

- **Generally Valid Settings:** Propose quantities and control whether **All Components** are displayed in the Goods Movements overview.

![OPK4 Generally Valid Settings](screenshots/3.png)

- **Individual Entry General:** Enable **Goods Movements** under *Error Handling/Logs* so posting issues are captured cleanly rather than silently skipped.

![OPK4 Individual Entry General](screenshots/4.png)

- **Additional Confirmation Controls:** Configure default confirmation type and goods movement termination/postprocessing behavior (`COGI` integration).

![OPK4 Confirmation Controls](screenshots/5.png)

---

## 5. Production Master Data Setup

### 5.1 Bill of Material (`CS01`)

A Production BOM (Usage `1`, Alternative `1`) is created for finished material **`BLOCKS F096FER2`** in Plant **`KE01`**.

- **Item `0010`:** `BLOCKS F096B` (`ICt: L`, Quantity: `2 PC` per `1 PC` finished product)
- **Item `0020`:** `BLOCKS F096` (`ICt: L`, Quantity: `2 PC` per `1 PC` finished product)
- **Validity:** `11/30/2026` – `12/31/9999`

![CS01 Material BOM](screenshots/6.png)

---

### 5.2 Production Version & Consistency Check (`C223`)

Production Version **`0001`** (`Backflush PV`) links `BLOCKS F096FER2` to Alternative BOM `1` (Usage `1`) for lot sizes `1` to `9,999 PC`.

- **Key Parameters:** `Lock` = `Not locked`, `Valid From` = `11/30/2026`, `Valid To` = `12/31/9999`, `Alt. BOM` = `1`, `BOM Usage` = `1`.

![C223 Production Version](screenshots/7.png)

#### Consistency Check
Running **Consistency Check** in `C223` verifies that the linked BOM is valid for the defined date range and lot size (`BOM exists` with no errors).

![C223 Consistency Check](screenshots/8.png)

---

## 6. End-to-End Process Execution

### 6.1 Production Order Creation & Release (`CO01`)

Transaction **`CO01`** creates Production Order **`1000495`** for `BLOCKS F096FER2` (`100 PC`, Plant `KE01`, Order Type `PP01`).

- Generate default operation `0010` (if no routing is assigned) and verify that `BLOCKS F096B` and `BLOCKS F096` are pulled into **Components** with the **Backflush** indicator active.
- Click the **Release** icon (green flag) to set the system status to **`REL`** and save the order.

> **Prerequisite:** Confirmations in `CO11N` are blocked (`RU125`) unless the production order has status **`REL`**.

![CO01 Production Order Creation and Release](screenshots/9.png)

---

### 6.2 Availability Checking Control (`OPJK`) — Release Prerequisite

If releasing the order triggers error **`CO288`** (*No checking rule maintained for operation*), maintain both Business Transactions for Plant **`KE01`** and Order Type **`PP01`** in **`OPJK`**:

- **Business Transaction `2` (Check availability during order release):** `Checking Rule` = **`PP`**, `Release material` = **`1`** (*User decides on release if parts are missing*), with `No check` enabled for PRT and Capacity availability.

![OPJK Order Release Checking Control](screenshots/10.png)

- **Business Transaction `1` (Check availability during order creation):** `Checking Rule` = **`PP`**, `No check` enabled for Material, PRT, and Capacity availability.

![OPJK Order Creation Checking Control](screenshots/11.png)

---

### 6.3 Order Confirmation & Automatic Goods Movements (`CO11N`)

Transaction **`CO11N`** (*Enter Time Ticket for Production Order*) is executed for Order **`1000495`**, Operation **`0010`** (Confirmation `3780`).

- Enter **`Yield` = `100 PC`** and set the confirmation type (`Final confirmation` for full order closure).

![CO11N Order Confirmation](screenshots/12.png)

#### Goods Movements Overview
Clicking **Goods Movements** on the toolbar displays all movements automatically proposed by SAP based on the BOM ratio (`2 PC` per `1 PC`) and Backflush settings:

| Material | Quantity | Plant | Debit/Credit | Movement Type | Process |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `BLOCKS F096FER2` | `100 PC` | `KE01` | `S` (Debit) | **`101`** | Automatic Goods Receipt (Finished Product) |
| `BLOCKS F096B` | `200 PC` | `KE01` | `H` (Credit) | **`261`** | Automatic Backflush Goods Issue (Component) |
| `BLOCKS F096` | `200 PC` | `KE01` | `H` (Credit) | **`261`** | Automatic Backflush Goods Issue (Component) |

![CO11N Goods Movements Overview](screenshots/13.png)

Upon saving, SAP posts all logistics and FI documents in a single step and returns:
> **`Confirmation saved (Goods movements: 3, failed: 0)`** *(Message No. `RU110`)*

---

## 7. Troubleshooting & Key Resolutions

| Error Message | Root Cause | Resolution |
| :--- | :--- | :--- |
| **`KI140`** | Order Management inactive in Controlling Area `POKE`. | Activated `Order Management = 1` in **`OKKP`**. |
| **`RU010`** | Missing confirmation parameters for `KE01 / PP01`. | Copied and saved `KE01 / PP01` confirmation parameters in **`OPK4`**. |
| **`CO288`** | Missing availability checking rule during order release. | Maintained Checking Rule `PP` for Business Transactions `1` and `2` in **`OPJK`**. |
| **`C+470`** | Material created before `OMS2` Value Updating was enabled, leaving Material Ledger unlinked. | Verified `OMX1` / `OMS2` and created clean material `BLOCKS F096FER2` with automatic ML link. |
| **`RU110` (Failed > 0)** | Missing storage location (`Loc.`) or insufficient unrestricted stock on `CO11N` Goods Movements screen. | Reprocessed failed movements in **`COGI`** after supplying `SLoc` and verifying stock in `MMBE`. |
| **`M7109`** | Stock G/L account `792000` (`BSX`) allowed direct manual posting. | Enabled **`Post Automatically Only`** on G/L Account `792000` (Company Code `POKE`) in **`FS00`**. |