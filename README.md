# predictive_modeling
git status
git add .
git commit -m "Finalize lr_fe pipeline with OOF threshold and reload check"
git push
## Classification Pipeline Summary
- **Data & split:** 500 rows, stratified 80/20 train/test split (`tenure_yrs`, `support_tickets`, `income_lpa`, `age` + ratio features).
- **Model selection (5-fold CV ROC-AUC):** `lr_fe` (0.670) beat `rf_fe` (0.635) and `hgb_fe` (0.592); test ROC-AUC was 0.659.
- **Thresholding:** Selected Youden's J threshold (`0.44`) on out-of-fold training probabilities to avoid test leakage (test precision 0.489, recall 0.579, F1 0.530, accuracy 0.61).
- **Artifacts:** `lr_fe_model.joblib` and `model_metadata.json` verified via reload smoke test.
