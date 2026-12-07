---
title: "Spotting Real Estate Bargains: A Supervised Learning Project from A to Z"
description: "What I built while following the OpenClassrooms supervised learning course: French property data, leak-free features, cross-validation over time, SHAP, BentoML, Evidently and MLflow."
date: 2026-12-07 00:00:00 +0000
categories: [Learning]
tags: [machine-learning, supervised-learning, mlops, python, polars, catboost, xgboost, shap, bentoml, evidently, mlflow]
---

I followed the OpenClassrooms course *Maîtrisez l'apprentissage supervisé* (Master supervised learning) and worked through every chapter myself, exercises included. This post is my summary. I go through the project in the order the course builds it, explain each step in my own words and keep only the code that matters.

The course follows a single project from the first chapter to the last, so it reads well as one story. It starts with a price estimate for French homes and ends with a model running behind an API, watched for drift.

If you would rather practise than read, the course is on [OpenClassrooms](https://openclassrooms.com/fr/courses/8431846-maitrisez-l-apprentissage-supervise), and the exercises with their solutions are in the official repository: [OpenClassrooms-Student-Center/8431846_Maitriser_apprentissage_supervise](https://github.com/OpenClassrooms-Student-Center/8431846_Maitriser_apprentissage_supervise). The code and variable names are in French, so I keep them as they are below.

## The problem

The fictional client is a network of real estate agencies. It wants something like a price guide for homes. You give the characteristics of a property and the system answers two questions: how much is this sale worth (a regression, target `prix`), and is it a bargain (a binary classification, target `en_dessous_du_marche`, "below the market").

For the second one, the rule is simple. We compute the average price per square metre in the city for the month of the sale. If the property sells more than 10% below that average, the target is 1. Otherwise it is 0.

A small note: the repository README talks about a department-level average, and the course text mentions a 15% threshold. The code joins at the city and month level with a 0.1 threshold. I follow the code.

The data comes from DVF (Demandes de Valeurs Foncières), the public record of property sales in France published by Etalab. It is enriched with macroeconomic data: interest rates, household debt ratio, the rent reference index and how savings are split. The period covers 2018 to the end of 2022. Covid included, which matters later.

## The stack

- Polars for data manipulation (the course also gives a Pandas version of each function)
- scikit-learn, XGBoost, CatBoost and statsmodels for the models
- SHAP for explainability
- BentoML to serve the model as an API
- Evidently to monitor drift
- MLflow to track experiments
- Poetry for the environment

The path to the data is read from an environment variable (`SUPERVISED_LEARNING_PROJECT_PATH`) in `settings.py`, so no notebook hardcodes a local path.

## Part 1: preparing the data

### Cleaning the raw sales

The `preprocessing.py` script starts from the raw file and produces `transactions_immobilieres.parquet`. In order, it:

- keeps sales from 1 January 2018 onwards;
- drops any sale that includes farmland, an industrial unit or an outbuilding, to keep plain housing only;
- extracts the year and month and computes the price per square metre;
- aggregates by city and month, and keeps only city-month pairs with more than 4 sales, because an average over two sales means little;
- removes the quarter of departments with the least activity;
- keeps the 5 regions with the most sales: Auvergne-Rhône-Alpes, Île-de-France, Nouvelle-Aquitaine, Occitanie and Provence-Alpes-Côte d'Azur.

One finding from the exploration stuck with me: very few cities regularly have more than two sales a month. The model can only work where there is enough market.

### Understanding with a linear regression

Before any complex model, the first exercise goes back to linear regression with `statsmodels`, on Paris only. The goal is interpretation, not performance.

We apply backward elimination: train with every variable, remove the one with the highest p-value if it is above 0.05, and start again. One at a time, because the p-values move after each retraining.

```python
import statsmodels.api as sm

model = sm.OLS(endog=y.to_pandas(), exog=X.to_pandas()).fit()
model.summary()        # read the p-values
X = X.drop("vefa")     # drop the worst one, then repeat
```

After removing `vefa` (off-plan sale) and then `mois_transaction` (month), we get roughly:

```
price ≈ 11,190 × surface − 12,930 × rooms − 8.23 × year
```

Each coefficient is read "all other things being equal". At the same surface, one extra room *lowers* the price by about €13,000. Surprising at first, but in Paris small, heavily divided flats sell at a premium. Five more square metres add about €56,000. The year barely counts.

### Feature engineering

This is the longest part, and the one I learned the most from. The course argues for a data-centric approach: improving the data often pays more than changing the algorithm.

From the file aggregated by city and month, we create variables that only look at the past:

```python
transactions_par_ville = (
    transactions_par_ville
    .sort(["departement", "ville", "id_ville", "annee_transaction", "mois_transaction"])
    .with_columns(
        pl.col("prix_m2_moyen").shift().over(CITY).alias("prix_m2_moyen_mois_precedent"),
        pl.col("nb_transactions_mois").shift().over(CITY).alias("nb_transactions_mois_precedent"),
        pl.col("prix_m2_moyen").rolling_mean(window_size=6).over(CITY)
            .alias("prix_m2_moyen_glissant_6mo"),
    )
)
```

Without the sort before `over()`, the rolling averages mix months out of order. The `shift()` avoids a nastier trap: the current month's average price is computed with the very sale we are trying to predict. The model would cheat without anyone noticing. That is data leakage.

Other variables complete the table:

- `ville_demandee` ("city in demand") is 1 when the city's share of its department's sales is above the 80th percentile;
- interest rates, with their variation and acceleration (first and second difference);
- latitude and longitude;
- property type and region, one-hot encoded.

### Removing redundant variables

A correlation matrix on the numeric variables shows a lot of duplicates. Last month's average price and the 6-month rolling average say almost the same thing, since prices move slowly. The number of rooms follows the surface. The savings indicators all follow the debt ratio.

We keep one per group. The final list is saved in `features_used.json`, with the categorical ones in `categorical_features_used.json`. Every later notebook loads these two files.

### Scaling, after the split

For scale-sensitive models (linear regression, SVM), we normalise with `StandardScaler` or `MinMaxScaler`. Order matters: split into train and test first, fit the scaler on train, and only apply it to test.

```python
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train[numerical_features])
X_test_scaled = scaler.transform(X_test[numerical_features])   # transform only
```

If you scale before splitting, the test set's mean and standard deviation leak into training, and the reported score is too optimistic.

### Picking the right cross-validation

A single train/test split can land on an "easy" test set by chance. So we move to cross-validation with `cross_validate`, which returns the mean and standard deviation of several metrics across the folds.

The course shows several variants. For me, this is the chapter that made the difference:

| Variant | When to use it |
|---|---|
| `StratifiedKFold` | imbalanced classes, to keep the same proportions in each fold |
| `LeaveOneGroupOut` | to test whether a model generalises to a region it has never seen |
| `TimeSeriesSplit` | time-ordered data: train on the past, test on the future |

With XGBoost on Occitanie and a `TimeSeriesSplit` (data sorted by date), the result is harsh:

| Metric | Train | Test |
|---|---|---|
| Precision | 0.81 | 0.41 |
| Recall | 0.51 | 0.26 |
| ROC AUC | 0.83 | 0.49 |

A test AUC of 0.49 is a coin flip. The model learns the past well but cannot predict the future. Between 2018 and 2022 there was Covid and then rising interest rates, so the folds do not share the same market. This lesson comes back in Part 3.

## Part 2: designing the model

### A baseline first

Before training anything, we set a reference point. The course suggests `DummyRegressor` and `DummyClassifier`, or a business rule. In the exercise, the "prediction" is simply the city's average price per square metre from the previous month.

Result on price: RMSE around €371,000, MAE around €242,000, and a strongly negative R². That makes sense, since it compares a price per square metre with a total price. The conclusion still holds: an average alone is not enough, and there is room for a real model. If XGBoost does not clearly beat a linear model, keep the linear one, which is easier to explain.

### Evaluating a regression in depth

We train a `CatBoostRegressor` and look at errors well beyond a global score:

- MAE, RMSE (which punishes large errors more) and R², on train and test;
- a scatter plot of predicted against actual values, with the ideal diagonal;
- the error histogram;
- errors region by region;
- errors against each variable.

To draw boxplots by category, you first undo the one-hot encoding with `pd.from_dummies`. Extreme errors cluster on a few profiles: sales that are not off-plan, cities with low demand, and Île-de-France.

### Evaluating a classification in depth

For bargains, accuracy is useless because the classes are imbalanced. We work with precision, recall, F1 and the confusion matrix. With imbalanced classes, the course prefers the precision-recall curve to the ROC curve, and shows how to pick the decision threshold instead of keeping the default 0.5. The F-beta score leans towards precision (beta < 1) or recall (beta > 1).

The choice depends on who uses the result. A buyer who receives a "bargain" alert mostly wants it to be true: precision. An agency prospecting for deals wants to miss none: recall.

In the exercise, each prediction of a Random Forest is labelled as a true positive, false positive, true negative or false negative. Then we compare the distribution of each variable among the errors and across the whole test set. Here nothing stands out: false positives and false negatives look like the rest of the data. The next lead would be the errors where the model is very confident, for example false positives predicted above 90%.

### Tuning hyperparameters

Grid Search tests every combination in a grid. It is exhaustive, and the bill climbs fast. Randomized Search samples combinations at random and gets almost the same result in much less time. Bayesian search picks each trial based on the previous ones, but scikit-learn does not offer it natively.

The data is now split three ways: train, validation to tune hyperparameters, and a test set that is only touched at the very end. The course also estimates the cloud cost of a large grid and advises spending time on feature engineering first.

## Part 3: making the model usable

### Explaining predictions with SHAP

An agency will not trust a number coming out of a black box. The course separates two questions. The first is global: which variables matter most to the model? Tree-based importance and permutation importance answer it, ideally both. The second is local: why did *this* sale get *this* price? That is where Shapley values come in.

```python
from shap import TreeExplainer

explainer = TreeExplainer(rf_regressor, approximate=True)
shap_values = explainer(X[features])
shap.plots.scatter(shap_values[:, "surface_habitable"], color=shap_values)
```

On Occitanie, with a Random Forest reduced to 6 variables, surface pushes the price up in an almost linear way, which matches common sense. The previous month's number of sales shows no clear pattern.

Two limits are worth keeping in mind. The model's mean error is about €11,000, so a SHAP contribution of that size may just be noise. And SHAP shows correlations, not causes.

### Serving the model with BentoML

To go from a notebook to a service, we save the models in BentoML's local store:

```python
bentoml.sklearn.save_model("transaction_value_estimator", xgb_regressor)
bentoml.sklearn.save_model("transaction_below_market_identifier", xgb_classifier)
```

Then we write a service that loads one regressor and one classifier per region and exposes a `predict` endpoint:

```python
@bentoml.service()
class TransactionPredictionRegion:
    def __init__(self):
        self.classifiers = {r: bentoml.models.get(f"transaction_below_market_identifier_{r}:latest") for r in REGIONS}
        self.regressors = {r: bentoml.models.get(f"transaction_value_estimator_{r}:latest") for r in REGIONS}

    @bentoml.api
    def predict(self, region: str, transactions: np.ndarray) -> tuple[np.ndarray, np.ndarray]:
        clf = bentoml.sklearn.load_model(self.classifiers[region])
        reg = bentoml.sklearn.load_model(self.regressors[region])
        return reg.predict(transactions), clf.predict(transactions)
```

`bentoml serve` starts the API locally on port 3000, with an auto-generated Swagger page. You can call it with curl, from Swagger or from Python. Then `bentoml build` and `bentoml containerize` produce a Docker image.

Loading all ten models at startup works here because they are light and there are only five regions. With more regions, one API instance per region would scale better.

A practical detail: BentoML has a dependency conflict with MLflow. It is not in `pyproject.toml`, only its version is noted in a comment. Plan a separate environment.

### Detecting drift with Evidently

Covid is perfect material for this chapter. The data is split into three periods: before March 2020, March 2020 to July 2021, and after July 2021.

The course separates data drift, when the distribution of the variables changes, from target drift, when the target itself moves. Concept drift is the most troublesome: the link between the variables and the target is no longer the same, and the market has changed its rules.

We train XGBoost on the pre-Covid period, predict on the other two, and let Evidently build the reports:

```python
from evidently.report import Report
from evidently.metric_preset import DataDriftPreset, TargetDriftPreset

report = Report(metrics=[TargetDriftPreset()])
report.run(reference_data=transactions_covid,
           current_data=transactions_post_covid,
           column_mapping=column_mapping)
```

Between the Covid period and after, Evidently finds no significant drift on the classification target (Jensen-Shannon distance). Each variable is, however, slightly less correlated with the target than before (Cramér's V). That is a weak signal to watch: the relationship between the data and the market may be starting to shift. On price, the average drops slightly after Covid, with no clear overall drift. The course suggests repeating the analysis region by region.

### Tracking every model with MLflow

The last piece is about memory. After a few weeks of experiments, nobody remembers which feature list or which data period produced which score.

We run `mlflow ui` (port 5000) and create one experiment per region. Each training becomes a *run* that records:

- the parameters (list of variables, `random_state`);
- cross-validation metrics (precision, recall, F1, mean and standard deviation, on train and test);
- the model itself;
- the dataset used;
- tags (region, data version, build date).

```python
with mlflow.start_run(run_name="catboost_Nouvelle-Aquitaine_post_covid"):
    scores, scores_dict, model = perform_cross_validation(
        X[features_2], y, CatBoostClassifier(verbose=False), StratifiedKFold(), ["recall", "precision", "f1"]
    )
    mlflow.log_param("features", features_2)
    for metric, value in scores_dict.items():
        mlflow.log_metric(metric, value)
    mlflow.sklearn.log_model(model, "catboost_classifier_post_covid")
```

The final exercise takes place in Nouvelle-Aquitaine. With `mlflow.search_runs`, we fetch the best pre-Covid model (highest test F1), reload it and run it on 2020-2021 data: F1 of 0.52, precision of 0.65, recall of 0.43. Then we train a new CatBoost on that recent data, with three extra variables (longitude, latitude, off-plan flag). Both are compared in MLflow before deciding which one to deploy.

The course ends on how to replace a model in production. In shadow mode, the new model predicts silently next to the old one and nobody sees its answers. In a canary release, it receives a small share of the traffic. In an A/B test, users are split into two groups and a statistical test decides.

## What I take away

Training the model takes a few lines. The real work is before and after: preparing data that does not cheat, then checking that the model holds when the market changes.

The habit that stuck most is asking, for every variable, whether I would really have known it at prediction time. The `shift()` on last month's price comes from that. Right behind it comes the choice of cross-validation. With a plain `KFold`, I would never have seen the AUC fall to 0.49 on future data, and I would have believed I had a good model.

The last habit is tracking experiments from the first run. Comparing the pre-Covid model with the retrained one took a few lines with `mlflow.search_runs`. Without it, I would have been scrolling through old notebook outputs trying to remember which run was which.

To work through it yourself, start with the [course](https://openclassrooms.com/fr/courses/8431846-maitrisez-l-apprentissage-supervise). The data is linked from the [repository](https://github.com/OpenClassrooms-Student-Center/8431846_Maitriser_apprentissage_supervise) README, and each chapter has its exercise and solution in `exercices/`. My advice: try each exercise before opening the solution.
