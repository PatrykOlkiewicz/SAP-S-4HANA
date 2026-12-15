# SAP S/4HANA MM – HANA-Based Supplier Evaluation

Real-time supplier evaluation combining **Hard Facts** (operational documents) and **Soft Facts** (questionnaires, classification).

* **Configuration:** SAP GUI (`SPRO`) or Fiori (`Supplier Evaluation Weighting and Scoring`)
* **Monitoring & Soft Facts:** Fiori-only
* **KPI Calculation Period:** Previous year to date

---

## 1. Customizing (Hard Facts)

**SPRO Path:**  
`IMG → Materials Management → Purchasing → Supplier Evaluation → Supplier Evaluation by Purchasing Category`

### 1.1 Activation
* **Node:** `Switch to Supplier evaluation By Purchasing Category`
* **Action:** Activate `Switch Status` checkbox.

![Switch Activation](screenshots/1.png)

### 1.2 Criteria & Weights
* **Node:** `Determine Criterion`
* **Action:** Activate criteria (`02 Quantity`, `03 Time`, `04 Price`, optionally `Quality`) and assign weights.
* **Rule:** 1 row per criterion; sum of active weights = **100%**.

![Determine Criterion](screenshots/3.png)

### 1.3 Variance-to-Score Mapping
* **Node:** `Determine Criterion Score`
* **Action:** Add multiple rows per criterion to map `Variance %` to `Score` (0–100 pts).

![Determine Criterion Score](screenshots/2.png)

### 1.4 Score Recalculation (Mandatory)
* **T-Code:** `SE38` / `SA38`
* **Report:** `MM_PUR_SEWS_VAR_SCORE_UPDATE`
* **Rule:** Execute after every change in scoring thresholds. Runs silently in background (no popup; verify status bar for errors).

---

## 2. Hard Facts Logic

| Criterion | Comparison Basis | Variance Rule |
| :--- | :--- | :--- |
| **Time** | PO Delivery Date vs. GR Date | `1 day = 1%` (both early & late count) |
| **Quantity** | Ordered Qty vs. Delivered Qty | Both excess & lower qty count |
| **Price** | PO Amount vs. Invoice Amount | Both higher & lower price count *(unlike LIS, which uses Info Records)* |
| **Quality** *(optional)* | Inspection Lots / Quality Notifications | Fewer complaints = higher score |

---

## 3. Monitoring (Fiori-Only)

* **Operational Supplier Evaluation:** Hard Facts score (weighted average of active criteria).
* **Adjust Operational Supplier Evaluation Score:** Manual adjustment of operational scores.
* **Overall Supplier Evaluation:** Combined Hard Facts + Soft Facts score.

![Operational Supplier Evaluation](screenshots/4.png)

---

## 4. Soft Facts (Fiori-Only)

* **Questionnaires (Process Flow):**  
  `Manage Questions` → `Manage Questionnaires` → `Manage Templates` → `Evaluate Suppliers` → `Display Scorecards` / `Supplier Evaluation by Questionnaire`
* **Classification Scorecard:** Strategic segmentation (spend, strategic importance, supply risk, compliance, social responsibility); integrates into Overall Evaluation.