# AI Fluency in Staff Performance Metrics

**Individual Assignment – AI Course**  
**Topic:** India Inc Pushes for AI Fluency in Staff Performance Metrics (HR Domain)

## Overview

This repository contains a complete end-to-end demonstration of how Python-based AI/ML can help organisations measure and act on employee AI fluency so that it can be incorporated into performance metrics and talent decisions.

## Deliverables

| Item | Location |
|------|----------|
| Jupyter Notebook (full implementation) | `notebook/AI_Fluency_Performance_Metrics.ipynb` |
| PowerPoint presentation (8–10 slides) | `presentation/AI_Fluency_Performance_Metrics.pptx` |
| Synthetic dataset | `data/employee_ai_fluency_synthetic.csv` |
| Dataset documentation | `docs/DATASET_DOCUMENTATION.md` |
| Model metrics (JSON) | `docs/model_metrics.json` |
| Visualisations | `visuals/` |
| Requirements | `requirements.txt` |

## How to Run the Notebook

```bash
# Create environment (recommended)
python -m venv venv
source venv/bin/activate   # or Windows equivalent

pip install -r requirements.txt

# Launch
jupyter notebook notebook/AI_Fluency_Performance_Metrics.ipynb
```

The notebook is self-contained: it loads the CSV from the relative `../data/` path, performs EDA, trains models and generates all key plots.

## Recommended Repository Structure

```
AI_Fluency_Performance_Metrics/
├── README.md
├── requirements.txt
├── data/
│   └── employee_ai_fluency_synthetic.csv
├── docs/
│   ├── DATASET_DOCUMENTATION.md
│   └── model_metrics.json
├── notebook/
│   └── AI_Fluency_Performance_Metrics.ipynb
├── presentation/
│   └── AI_Fluency_Performance_Metrics.pptx
└── visuals/
    ├── 01_target_distribution.png
    ├── 02_feature_distributions.png
    ├── 03_fluency_by_department.png
    ├── 04_correlation_heatmap.png
    ├── 05_drivers_by_level.png
    ├── 06_confusion_matrix.png
    └── 07_feature_importance.png
```

## Key Results (Summary)

- **Model:** Random Forest Classifier (primary) + Logistic Regression baseline
- **Test Accuracy:** ~0.75
- **Macro-F1:** ~0.75
- **5-fold CV Macro-F1:** ~0.72
- Strongest drivers of AI Fluency: AI Training Hours, AI Tools Used, AI Projects Completed, AI Certifications
- Performance Rating alone is only a weak predictor → high performers still need deliberate AI exposure

## Important Notes

- The dataset is **synthetic / proxy** data created for this academic assignment. It is not real employee data.
- Full documentation of generation logic and limitations is in `docs/DATASET_DOCUMENTATION.md`.
- The notebook contains explicit discussion of managerial insights, limitations and Responsible AI considerations.

## Submission Checklist

- [x] Jupyter Notebook with complete workflow
- [x] PowerPoint presentation (8–10 slides)
- [x] Dataset + documentation
- [x] Visualisations
- [x] README and requirements
- [ ] Upload this repository to GitHub (make public or grant instructor access)
- [ ] Submit GitHub URL via Moodle
- [ ] Complete Google Form: https://forms.gle/WoiECqJjHmBeumBGA

**Deadline:** 22 December 2026
""")