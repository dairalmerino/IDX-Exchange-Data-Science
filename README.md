# IDX Exchange — California Home Closing-Price Prediction

Predicting residential single-family closing prices from property characteristics and location. This project follows the workflow from data exploration and cleaning through baseline models, feature engineering, XGBoost tuning, and evaluation across price bands.

The final comparison shows a tradeoff: **Random Forest achieved the lowest average absolute and percentage errors, while tuned XGBoost achieved the highest R² and lowest RMSE.**

## Data sources

**Property sales:** Six CRMLS sold-listing exports supplied for the IDX Exchange project, covering **November 2025 through April 2026**. The target is `ClosePrice` in US dollars. The analysis is restricted to California records with `PropertyType = Residential` and `PropertySubType = SingleFamilyResidence`.

The recorded run imported **122,756 records** and produced **60,604 cleaned sales**. Original sales files are not distributed with the repository; `data/` is excluded by `.gitignore`. Reproducing the cleaning and training requires access to the project-provided exports.

**School districts:** The California Department of Education's [California School District Areas 2024–25](https://data.ca.gov/dataset/california-school-district-areas-2024-25/resource/7dfaf005-58eb-45db-93b1-7aff091b2172), retrieved through its linked [ArcGIS service](https://services3.arcgis.com/fdvHcZVgB2QSRNkL/arcgis/rest/services/SchoolDistrictAreas2425/FeatureServer/0). Property coordinates are joined to elementary, high, and unified district boundaries. The cached snapshot, source metadata, and geometry-repair audit are stored in `artifacts/school_districts_2024_25/`.

## Preprocessing and feature engineering

The preprocessing notebook applies the following rules and retains review artifacts:

- Restrict records to California residential single-family sales; require finite positive prices, parseable sale dates, and nonmissing listing keys.
- Remove exact duplicates and set aside all records belonging to conflicting listing keys. Eleven individually reviewed sale-price anomalies are also set aside rather than assigned inferred corrections.
- Convert invalid or explicitly screened property measurements to missing values while retaining the property rows. Preserve original changed values in a measurement audit; do not automatically trim legitimate high prices or large properties by percentile.
- Fit numeric median imputation, missing indicators, scaling, and categorical imputation/one-hot encoding on each training fold only. ZIP codes and district codes are categorical labels.
- Exclude listing prices, days on market, agent details, identifiers, and sale date from model inputs. Sale date determines chronological splits.

Feature experiments tested property age, bed/bath ratio, living area per bedroom, log living area, and log lot size. Undefined ratios remain missing. Logs helped Linear Regression, but did not improve the final XGBoost validation results; ratios also failed to improve its MAE. Age duplicates year-built information within the 2026 sample.

The final Random Forest and XGBoost comparison uses the same **14 predictors**:

| Group | Predictors |
| --- | --- |
| Property | `LivingArea`, `LotSizeSquareFeet`, `BedroomsTotal`, `BathroomsTotalInteger`, `GarageSpaces`, `Stories`, `YearBuilt` |
| Location | `Latitude`, `Longitude`, `City`, `PostalCode` |
| School districts | `ElementaryDistrictCode`, `HighDistrictCode`, `UnifiedDistrictCode` |

`ParkingTotal` was removed after earlier validation experiments. The spatial join preserves one row per property, with separate columns for overlapping district types. The recorded training join assigned at least one district to **99.5%** of properties; seven invalid boundary geometries were repaired and audited. District membership describes geography, not school quality.

## Models and evaluation design

Models tested include **Linear Regression, Decision Tree, Random Forest, and XGBoost**, alongside simple mean/median prediction references. Ridge was used in preprocessing to compare available training-window lengths.

| Partition | Sale months | Rows |
| --- | --- | ---: |
| Final training | January–March 2026 | 27,974 |
| Historical test | April 2026 | 12,480 |
| Outside the selected final training window | November–December 2025 | 20,150 |

Earlier validation selected a three-month training window. Subsequent model and feature comparisons used **January → February** and **January–February → March** folds. Hyperparameters were ranked by equal-weight mean monthly validation MAE.

XGBoost tuning tested eight combinations of `max_depth` (3, 6), `learning_rate` (0.03, 0.1), and `n_estimators` (200, 500). The selected configuration was **depth 6, learning rate 0.1, and 500 trees**, using squared-error loss. The comparison Random Forest uses **100 trees**, no depth limit, minimum leaf size 1, and `random_state=42`.

## Results

The following results use identical features and the same **12,480 April properties**. “Validation-selected” refers to XGBoost's hyperparameters, selected on earlier months and then refitted on January–March.

| Model | MAE ↓ | RMSE ↓ | R² ↑ | MAPE ↓ | MdAPE ↓ |
| --- | ---: | ---: | ---: | ---: | ---: |
| Random Forest | **$241,295** | $859,907 | 0.6962 | **15.75%** | **9.23%** |
| Starter XGBoost | $327,353 | $878,504 | 0.6829 | 26.81% | 17.91% |
| Validation-selected XGBoost | $251,189 | **$811,825** | **0.7292** | 18.43% | 12.28% |

MAE and RMSE measure dollar errors; RMSE gives greater weight to large misses. MAPE is the mean absolute percentage error, and MdAPE is the median. Percentages are reported on a 0–100 scale. The earlier Linear Regression baseline had April R² **0.6478** and MAE **$357,649**, using the original 12 predictors; it is a separate feature configuration.

**Recommendation:** Random Forest is preferred under the study's primary MAE criterion and has lower overall percentage errors. Tuned XGBoost is preferred when squared-error performance is the priority. Neither model is best across every measure.

Additional findings from evaluation:

- All models achieved their lowest MdAPE in the **over $500k–$1m** band. Random Forest had the lowest MdAPE in every band.
- Above **$2m**, tuned XGBoost had lower MAE, RMSE, and MAPE than Random Forest, while their MdAPE values were close.
- All models overpredicted on average at or below $1m and underpredicted above $2m. Large high-price dollar underpredictions outweighed lower-band overpredictions, resulting in average underprediction overall.
- Excluding eight sales below $100k for a sensitivity check changed MAPE only slightly and left model rankings unchanged. All sales remain in the main evaluation.
- Shallower XGBoost trees and stronger regularization reduced training–validation gaps but worsened validation MAE. A smaller gap alone did not identify the better predictor.

Exact metrics and settings are recorded in [Week 7 results](artifacts/week7/advanced_model_results.json) and the [Week 8 evaluation report](artifacts/week8/evaluation_report.json).

## Repository guide

| File or directory | Purpose |
| --- | --- |
| [01_exploration.ipynb](notebooks/01_exploration.ipynb) | Data scope, distributions, missingness, duplicates, and location checks |
| [02_preprocessing.ipynb](notebooks/02_preprocessing.ipynb) | Cleaning, audits, training-window selection, and split export |
| [03_baseline_model.ipynb](notebooks/03_baseline_model.ipynb) | Linear Regression baseline |
| [04_model_comparison.ipynb](notebooks/04_model_comparison.ipynb) | Decision Tree, Random Forest, property features, and school-district joins |
| [05_advanced_models.ipynb](notebooks/05_advanced_models.ipynb) | XGBoost tuning, model comparisons, diagnostics, and Week 8 prediction handoff |
| [06_evaluation.ipynb](notebooks/06_evaluation.ipynb) | MAPE/MdAPE, price-band comparisons, directional bias, and sensitivity analysis |
| `data/raw/` | Local source files and generated preprocessing exports; excluded from Git |
| `results/` | Earlier baseline results |
| `artifacts/` | Boundary snapshot, model/evaluation reports, and prediction handoff files |

## Re-run the analysis

### 1. Set up Python

The recorded modeling environment used **Python 3.13.11**. From the repository root, create a Python 3.13 environment and install the scientific-package versions recorded in the reports:

```bash
conda create -n idx-housing python=3.13 -y
conda activate idx-housing
python -m pip install numpy==2.3.5 pandas==2.3.3 matplotlib==3.10.7 scikit-learn==1.7.2 geopandas==1.2.0 shapely==2.2.0 xgboost==3.4.1
python -m pip install seaborn jupyterlab ipykernel
python -m ipykernel install --user --name idx-housing --display-name "Python (idx-housing)"
jupyter lab
```

Open the notebooks in JupyterLab or VS Code and select **Python (idx-housing)**. Install packages in that environment rather than an unrelated base environment. The commands above reproduce the recorded core package versions; they are not a complete dependency lockfile. See the [JupyterLab installation guide](https://jupyterlab.readthedocs.io/en/stable/getting_started/installation.html) for platform-specific setup.

### 2. Supply the source data

Place the six project-provided `CRMLSSold*.csv` files in `data/raw/`. For the recorded run, these are the monthly exports from November 2025 through April 2026, named `CRMLSSold202511.csv` through `CRMLSSold202604.csv`.

The first two notebooks read only files with that prefix, so generated cleaned CSVs can remain in the same directory. Data access is required for a full rerun; saved notebook outputs and aggregate JSON reports can be reviewed without the source exports.

### 3. Run notebooks in order

1. Run **01** to inspect the source records and review data-quality issues.
2. Run **02** from top to bottom, including its final export cells. It writes `data/raw/cleaned_single_family_sales.csv`, the split-labeled `cleaned_single_family_sales_with_splits.csv`, audit files, and preprocessing metadata. Later notebooks also support the split export directly under `data/` for older runs; `data/raw/` takes precedence when both exist.
3. Run **03** for the baseline and **04** for model and feature comparisons. Notebook 04 downloads the public district boundaries if the cache is absent; this first download requires internet access. Keep the snapshot and metadata together so later hash checks succeed.
4. Run **05**, including the **Week 8 handoff** immediately after the April comparison. This saves `artifacts/week7/april_evaluation_predictions.npz` and `april_evaluation_manifest.json`. These contain the original April predictions and alignment/provenance information. Later exploratory feature and complexity experiments do not replace them.
5. Run **06** from top to bottom and execute its final export cell. It writes **`artifacts/week8/metrics_summary.csv`** and `evaluation_report.json`. The CSV has one overall row and four price-band rows per model. Notebook 06 can run independently once the Week 7 handoff files are available; it does not retrain models.

Run cells in order within a fresh kernel for each notebook, then save the outputs. The notebooks resolve paths from either the repository root or `notebooks/`. Re-running export cells replaces their generated reports. Changing source data, cleaning rules, package versions, or boundary snapshots can change results; hashes and versions are recorded to help identify those changes.

## Optional prediction app

The optional Week 9 Streamlit app is **not included in this repository**. There is currently no `app.py` or exported inference pipeline, so there is no working app to launch from this checkout.

If the app is added later, its setup must include a saved preprocessing/model pipeline and the inputs needed to construct the same features used during training. The current models require location and other fields beyond living area, bedrooms, bathrooms, and lot size. A four-input app would need a separately trained and evaluated model or a documented way to obtain the remaining inputs.

Once an `app.py` and compatible saved pipeline have been implemented, the standard launch commands from the repository root are:

```bash
python -m pip install streamlit joblib
python -m streamlit run app.py
```

These commands describe the future app workflow, not an available deliverable. See the [Streamlit run documentation](https://docs.streamlit.io/develop/api-reference/cli/run).

## Limitations

April was inspected in earlier weeks, and later feature and regularization experiments reused historical validation months. Reported results are historical comparisons, not a newly untouched test estimate. A future uninspected period is needed for stronger confirmation.

The data contain sold single-family properties rather than a representative sample of all off-market homes. Listing-key uniqueness does not rule out repeated physical addresses, and nearby sales can share market information. Measurement screens, remaining source anomalies, sparse/unseen categories, and applying 2024–25 boundaries to 2026 sales also affect interpretation. Model inputs must be verified as available at the intended prediction time. Price-band findings are descriptive and do not establish statistical significance or a rule for selecting a model using an unsold home's unknown final price.
