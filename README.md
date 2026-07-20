# CodeAlpha — Data Science Internship
3 completed projects, each as a self-contained, runnable Jupyter notebook with its own
data (where applicable), charts, README, and requirements file.

| # | Project | Task | Headline Result |
|---|---|---|---|
| 01 | [Iris Flower Classification](01_Iris_Classification/) | Task 1 | SVM classifier reaches 96.7% test accuracy |
| 02 | [Car Price Prediction](02_Car_Price_Prediction/) | Task 3 | Random Forest reaches R² = 0.959, avg. error $1,265 |
| 03 | [Sales Prediction](03_Sales_Prediction/) | Task 4 | Polynomial Regression reaches R² = 0.987; Radio has the best marginal ROI |

## Getting Started
Each project folder is fully independent — `cd` into any one and follow its own README:

```bash
cd 01_Iris_Classification
pip install -r requirements.txt
jupyter notebook Iris_Classification.ipynb
```

## What Makes These "Best Practice"
Every notebook in this collection follows the same reliability standard:
- **Reproducible**: fixed random seeds, pinned dependency versions, directory-independent paths.
- **Fails loudly, not silently**: missing files, schema mismatches, and bad data values raise
  clear assertion errors immediately, instead of producing wrong results downstream.
- **Leak-free modeling**: preprocessing (scaling/encoding) is fit only on training data via
  scikit-learn `Pipeline`s, never on the full dataset before splitting.
- **Self-documenting**: a table of contents, markdown explanations before each section, and a
  conclusion summarizing findings in plain, business-relevant language.
- **Clean structure**: `data/` for inputs (where external data is used), `charts/` for
  generated visuals, one notebook, one README, one requirements file.

## Submission Checklist (per CodeAlpha instructions)
- [ ] Push each project to its own GitHub repo: `CodeAlpha_<ProjectName>`
- [ ] Record a short video walkthrough and post it on LinkedIn, tagging @CodeAlpha
- [ ] Include the GitHub repo link in the LinkedIn post
- [ ] Submit via the internship's submission form

---
*CodeAlpha Data Science Internship — 3 of 4 tasks completed (minimum required: 2–3).*
