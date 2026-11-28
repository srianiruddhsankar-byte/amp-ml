# AMP-ML: Antimicrobial Peptide Activity Prediction

Predicts whether a peptide is **active or inactive against *Escherichia coli*** using only features computed from its amino-acid sequence.

Built as a project for my AI & ML minor.

Antimicrobial peptides (AMPs) are a promising alternative to conventional antibiotics. Screening them in the lab is slow, so a quick sequence-based filter helps decide which candidates are worth testing.

## What the notebook does

1. **Loads MIC data** for peptides tested against *E. coli* (exported from the [DBAASP](https://dbaasp.org) database).
2. **Cleans the data:** keeps only standard amino-acid sequences and converts MIC values from µM to µg/mL using each peptide's molecular weight.
3. **Labels each peptide:** active if MIC ≤ 32 µg/mL, inactive otherwise, and checks class balance.
4. **Engineers features** with the [`peptides`](https://pypi.org/project/peptides/) library: length, net charge, hydrophobicity, hydrophobic moment, isoelectric point, aliphatic index, and the percentage of each of the 20 amino acids.
5. **Trains and compares three models:** SVM, Random Forest and Gaussian Naive Bayes, scored on accuracy, precision, recall and F1.
6. **Explains the Random Forest** with its top 10 feature importances.
7. **Runs a shuffled-sequence control:** amino acids are shuffled inside each sequence (same composition, different order) and the best model is retrained. This tests whether the *arrangement* of residues matters, or only the composition.

## Run it

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook amp_prediction.ipynb
```

Place your DBAASP export as `dbaasp_ecoli.csv` next to the notebook. If your column names differ, edit `SEQ_COL`, `MIC_COL` and `UNIT_COL` in the **Configuration** cell.

## Tech

Python · pandas · NumPy · scikit-learn · peptides · matplotlib · seaborn · Jupyter
