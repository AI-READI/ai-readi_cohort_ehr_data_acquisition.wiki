## Minimum QC Before Declaring Data Fit-for-Use in AI-READI Research
Preliminary checks should confirm the presence, plausibility, and correct linkage of diabetes‑relevant medications and labs (e.g., metformin/insulin/SGLT2/GLP‑1, HbA1c, fasting glucose)

Type 2 diabetes patients should have records representing their diagnosis in the CONDITION_OCCURRENCE domain, laboratory measurements relevant to diabetes management (e.g., HbA1c and glucose) in the MEASUREMENT domain, and records of diabetes-related medications in the DRUG_EXPOSURE domain. The presence and appropriate linkage of these records should be verified as part of routine data quality assessment to ensure the data are fit for diabetes research and analytics.

Tailor checks to the cohort: because the data will be used for Type 2 diabetes research, include targeted quality checks for medications and labs commonly associated with Type 2 diabetes (e.g., metformin, insulin, SGLT2 inhibitors, GLP-1 agonists; HbA1c, fasting glucose, lipid panel, creatinine).

### Preliminary Validation

Confirm:

- Presence of diabetes-related medications
- Presence of diabetes-related laboratory measurements
- Correct linkage to PERSON and VISIT records
### QC Check List

Coverage: sufficient number of patients with diabetes diagnosis or treatment to support the intended analyses.

Key data presence: drug_exposure entries for common diabetes medications and measurement entries for HbA1c and glucose exist where expected.

Linkage: diabetes medications and labs correctly reference PERSON and VISIT_OCCURRENCE (no orphans/unlinked visits)

Completeness/timing: dates and sequence of diagnoses, medications, and labs make clinical sense (e.g., baseline labs preceding treatment changes)

Plausibility: lab values and dosages fall within clinically plausible ranges; flag extreme values for review

Consistency: coding (drug and lab concept IDs) is consistent and mappable to standard concepts

Missingness impact: quantify missingness for key variables and assess whether it biases cohort selection or outcomes

Examples include:

#### Medications

- Metformin
- Insulin
- SGLT2 inhibitors
- GLP-1 receptor agonists

#### Laboratory Tests

- HbA1c
- Fasting glucose
- Lipid panel
- Creatinine

## Suggested Standard Concept IDs

### Type 2 Diabetes Concepts

| Concept ID | Concept |
|------------|----------|
| 201826 | Type 2 diabetes mellitus |
| 201820 | Diabetes mellitus |
| 40484648 | Uncontrolled type 1 diabetes |
| 201254 | Type 1 diabetes |

### HbA1c Measurements

| Concept ID | Concept |
|------------|----------|
| 3004410 | Hemoglobin A1c/Hemoglobin.total in Blood by HPLC (NGSP/DCCT %) |
| 3000963 | Hemoglobin A1C measurement |

### Glucose Measurements

| Concept ID | Concept |
|------------|----------|
| 3003692 | Fasting Glucose [Moles/volume] in Serum or Plasma |
| 4149519 | Glucose measurement |

### Drug Concepts

| Drug | Concept ID |
|------|------------|
| Metformin | 1503297 |
| Insulin | 45884660 |
| Empagliflozin | 45774751 |
| Dapagliflozin | 44785829 |
