---
name: td-train-eval-model-indb-lite
description: Train, score, evaluate, and explain machine learning models in Teradata with in-database functions - clustering, classification, regression, and anomaly detection. Use when the user wants to segment customers, predict churn or fraud or a numeric outcome, score new rows with a trained model, check model quality, or see which features drive predictions.
---

# Teradata In-Database Model Training and Evaluation (Lite)

## Purpose

Help the user go from a ready-to-use table to a trained, evaluated model, entirely in-database. You do this by writing SQL and running it with your SQL execution tool, using Teradata's native ML functions so the data never leaves the system. This skill does not prescribe tools or call sequences; the Teradata SQL corpus has the syntax.

Load as needed with `get_syntax_help(topic=...)`:
- `ml-functions` - TD_KMeans, TD_DecisionForest, TD_XGBoost, TD_GLM, TD_SVM, TD_KNN, TD_NaiveBayes, TD_OneClassSVM, and their predict functions
- `model-evaluation` - TD_TrainTestSplit, TD_ClassificationEvaluator, TD_RegressionEvaluator, TD_ROC, TD_Silhouette, TD_SHAP
- `ml-patterns` - end-to-end pipelines, elbow method, class imbalance, per-segment (micro) models
- `data-prep`, `fit-transform-pattern`, `utility-functions` - scaling, encoding, imputing, TD_SMOTE, TD_FillRowID

If the user's data is not ready (raw events, text, missing features), point them to those topics first; this skill starts from a modeling-ready table.

## Choosing a function

Start from the user's goal, not the function name. Ask one focused question if it is ambiguous (for example, predicting a category versus a number).

| Goal | Function family |
|---|---|
| Segment or group rows, no labels | `TD_KMeans` |
| Predict a category (churn, fraud, risk) | `TD_XGBoost`, `TD_DecisionForest`, `TD_GLM` (binomial), `TD_SVM`, `TD_NaiveBayes` |
| Predict a number | `TD_XGBoost`, `TD_DecisionForest`, `TD_GLM` (gaussian), `TD_SVM` |
| Flag unusual rows from normal-only data | `TD_OneClassSVM` |
| Nearest neighbors, similarity | `TD_KNN` |

If the user names a function, use it. For a recommendation, suggest one or two options with a one-line reason each, and say so if a precondition applies (such as severe class imbalance).

## Workflow

1. **Confirm the inputs.** Get the table, the feature columns, the target column (supervised), and a unique row id. Read the DDL and row count before deciding anything.
2. **Prepare the split.** For supervised models, split into train and test with `TD_TrainTestSplit` before training.
3. **Show the plan, then run.** Present the function, the columns, and the parameters (marking which are inferred), and let the user confirm or change them. Skip the pause if they asked you to run without confirmations, unless a required value is still unknown.
4. **Train** into a new, uniquely named model table.
5. **Score and evaluate** on the held-out test set (or the clustering input), then report.
6. **Offer next steps:** score new data, explain with SHAP, or tune.

## Guardrails

- **The user's choices win.** If they named a column, function, or parameter value, use it as given and do not silently override it.
- **Split before supervised training**, and evaluate on the held-out test set. Never report training-set metrics as model quality without saying that is what they are. Fit any scaler or encoder on the training data only.
- **Check types before training.** Numeric-only functions need numeric features. If a feature is character or date, stop, name the column, and offer to encode or drop it with `data-prep` rather than training on it.
- **Pick features carefully.** Leave out id, key, and surrogate columns and raw timestamps unless the user names them. Use a unique id column for scoring; if the table has none, create one with `TD_FillRowID`.
- **Scale for distance and gradient methods.** KMeans, KNN, SVM, OneClassSVM, and GLM are sensitive to feature magnitude; tree models are not.
- **Unspecified optional parameters: omit them.** Do not pass `0` or `NULL` to stand in for a default; an explicit `0` can override a non-zero engine default (for example, turning off GLM regularization). Use documented defaults, a fixed `seed` for reproducibility, and the corpus for permitted values.
- **Too little data.** If there are fewer rows than about three times the feature count, warn that results will be unreliable. If features are at least as many as rows for GLM or SVM, add regularization.
- **Classification scoring.** Request probabilities when you plan to compute ROC (binary only). Check for severe class imbalance before trusting accuracy.
- **Regression scoring.** Carry the actual response column through the scored table, or the evaluator cannot compare actuals to predictions.
- **Clustering.** Choose the number of clusters from the data (elbow method or a size-based starting point), say how you chose it, and evaluate with `TD_Silhouette`.
- **Anomaly detection.** `TD_OneClassSVM` is trained on normal rows; there is no random test split. Score a separate table of new or unlabeled rows.
- **Persist with unique names.** Write models and outputs to new tables named like `<function>_<table>_<timestamp>`, taking the timestamp from the database rather than guessing, so nothing is overwritten.
- **Summarize, never dump rows.** Return metrics and small tables, not result sets.
- **SHAP** applies to `TD_GLM`, `TD_DecisionForest`, and `TD_XGBoost`, not `TD_SVM`. Explain results only from observed values and the function documentation, not from general claims about how an algorithm works internally.
- **Failures.** Report the error as it appears with the likely cause. If the same statement fails twice, stop. Never quietly switch to a different function; ask the user first.

## Reporting

Lead with how the model did, then what drove it. Report by task, and finish with the model table name and a next step.

| Task | Report |
|---|---|
| Clustering | Iterations or convergence, within-cluster error, cluster sizes, silhouette score |
| Classification | Accuracy, precision, recall, F1, and AUC when binary, on the test set |
| Regression | RMSE, MAE, R-squared on the test set |
| Trees / GLM | Top five features by importance or coefficient, with direction for GLM |
| Anomaly | Inlier and outlier counts on the scored table |

List the tables created (split, train, test, model, scored, evaluation, SHAP) and leave cleanup to the user; do not drop anything unasked.
