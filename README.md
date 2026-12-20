# rapidminer-liver-disease-prediction
# Liver Disease Prediction by Age Group (RapidMiner)

Data mining workflow in **RapidMiner Studio (10.2.000)** using the **Indian Liver Patient** dataset (`indian_liver_patient.csv`) to inspect clinical biomarkers and train age-segmented Decision Tree models (`Age < 45` vs. `Age >= 45`).

## What’s Inside
- `processes/liver_disease_age_split.rmp` — RapidMiner process XML (`Retrieve`, `Select Attributes`, `Set Role` with `Gender` as label, `Multiply`, `Filter Examples` at age 45, and two `Decision Tree` branches).
- `reports/liver_disease_report.pdf` — Academic report (*Liver Disease Prediction in Different Age Groups*, LPU MCA Data Science).
- `data/.gitkeep` — Placeholder for the local dataset (not committed).

## Workflow Summary
- **Selected attributes:** `Age`, `Gender`, `Total_Bilirubin`, `Total_Protiens`, `Albumin`, `Alkaline_Phosphotase`, `Aspartate_Aminotransferase`, `Alamine_Aminotransferase`.
- **Target role in XML:** `Gender` is set as `label` (note: the accompanying report discusses liver disease prediction/literature benchmarks, so treat the XML role assignment as a caveat when reproducing).
- **Segmentation:** Split into `< 45` and `>= 45` age cohorts, each feeding a parallel Decision Tree (`max_depth=10`, pruning & prepruning enabled).

## Notes & Caveats
- The report cites external literature/benchmark tables (including PSO-SVM and 10-fold CV numbers); keep those clearly separated from the RapidMiner XML workflow.
- The PDF also has minor typos/dimension slips in places (e.g., title spelling and swapped rows/columns wording), so clean them up if you reuse the report externally.

## How to Run
1. Place `indian_liver_patient.csv` in your RapidMiner Local Repository (`//Local Repository/data/indian_liver_patient`).
2. Open `processes/liver_disease_age_split.rmp` in RapidMiner Studio 10.2+ and run the process.
```[cite: 43, 44, 45, 46, 50, 55, 61, 62]

### `.gitignore`
```gitignore
*.csv
!data/.gitkeep
__pycache__/
.DS_Store
