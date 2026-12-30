# Student burnout labels · classification exercise

[Evaluation notebook](burnout_model.ipynb) · [Sample data](burnout_dataset.xls) · [Original notebook](https://github.com/kalyan-ds/AI-Burnout-Predictor/blob/16901a208508bb9f4d8d0919134a34e704d4a0b4/burnout_model.ipynb)

This exercise demonstrates how to compare a classifier with a simple baseline using a tiny hand-created dataset. It cannot establish burnout risk for individual students.

## What the data shows

The file contains 10 rows and eight distinct combinations of study hours, sleep hours and screen time. Screen time exactly duplicates study hours, so the model uses only study and sleep hours. All five positive examples have five or more study hours. All three negative examples have four or fewer. That simple separation explains why a perfect score here offers little evidence of generalization.

## Evaluation

After removing duplicates, three stratified folds (seed 42) give each example one out-of-fold prediction. The logistic regression pipeline fits its scaler inside each training fold.

| Method | Correct predictions | False positives | False negatives |
| --- | ---: | ---: | ---: |
| Majority label | 5 of 8 | 3 | 0 |
| Logistic regression | 8 of 8 | 0 | 0 |

The earlier README described a larger survey and performance figures that cannot be reproduced from this repository. These results cover only the sample file.

## Reproduce

```bash
python -m pip install notebook pandas scikit-learn==1.8.0
jupyter notebook burnout_model.ipynb
```

Run the notebook from the repository root. Despite its extension, the sample file contains comma-separated text. The notebook trains fresh models and leaves the original saved model untouched.

**Next experiment:** Use a documented dataset with independently measured labels and a separate test cohort before drawing conclusions about predictive performance.
