# Consumption Forecasting Pipeline on Microsoft Azure

**Project report · PJME hourly electricity demand · November 2026**

This project implements a consumption prediction workflow using Azure Data Factory, Azure Data Lake Storage, and Azure Machine Learning Designer. It covers data ingestion, preparation, calendar feature engineering, regression model training, evaluation, model registration, and the creation of a real-time inference pipeline.

The training and inference pipeline jobs completed successfully. The recorded evaluation reports a mean absolute error of **948.3512 MW** and an **R² of 0.9435138**. These results require qualification: the captured training configuration uses a randomized split, while the project requires a chronological split. Endpoint deployment was initiated, but the available screenshot shows **Transitioning**, without a usable REST endpoint or a successful prediction response.

This report follows the [project brief](azure_ml_forecasting_pipeline.md) and the [implementation guide](azure_forecasting_designer_guide_implementation.md). Screenshots taken on **27 November 2026** provide execution evidence; the local CSV and notebook provide supporting data analysis. Where the screenshots differ from the guide, the observed settings are reported explicitly. The guide's optional command-line training route is outside the implementation documented here.

## 1. Project objectives and scope

The brief places the project in a fintech setting, with the goal of building an end-to-end consumption forecasting system. This implementation uses **PJME hourly electricity demand** as the demonstration dataset. The target is `PJME_MW`, measured in megawatts, rather than customer financial consumption.

The objectives are to:

- Organize source data in a dated raw storage layer.
- Configure reusable ingestion and machine learning resources.
- Clean the data and derive meaningful time features.
- Train and evaluate a model through Azure ML Designer.
- Preserve the trained model and prepare it for inference.
- Document data quality, traceability, resource settings, and governance limitations.

The implemented model is **Decision Forest Regression using calendar features**. It estimates demand for a supplied timestamp; it does not use previous demand observations, weather, or holiday information.

## 2. Architecture

```mermaid
flowchart TD
    A[Local PJME CSV] --> B[Storage: forecasting/landing]
    B --> C[Azure Data Factory: metadata check and copy]
    C --> D[Storage: forecasting/raw/YYYY/MM/DD]
    D --> E[Azure ML datastore: forecast_lake]
    E --> F[Designer: Import Data]
    F --> G[Clean, deduplicate, and convert timestamp]
    G --> H[Generate calendar features]
    H --> I[Split Data: 80% / 20%]
    I --> J[Train Decision Forest Regression]
    I --> K[Score test data]
    J --> K
    K --> L[Evaluate Model]
    J --> M[Saved trained model]
    M --> N[Real-time inference pipeline]
    N --> O[Container Instance deployment initiated]
```

Data Factory handles the file ingestion stage. Azure ML Designer handles preparation, training, and inference. The supplied evidence shows these stages configured separately; it does not show an ADF activity automatically triggering Azure ML training.

### Resource configuration

| Resource or setting | Implementation / evidence |
| --- | --- |
| Resource group | `elgrach-ilias`, as documented in the implementation guide |
| Storage account | `stforecastdev` |
| Storage container | `forecasting` |
| Data Factory | `adf-forecast-dev-ne` |
| ADF linked service | `AzureDataLakeStorage1`, configured for Azure Data Lake Storage Gen2 |
| ADF dataset / pipeline | `ds_lake_binary` / `pl_ingest_pjme` |
| Azure ML workspace | `mlw-forecast-dev-ne3` |
| Workspace region | North Europe, supported by the registered model's asset URI |
| Azure ML datastore | `forecast_lake`, Azure Blob Storage type |
| Compute cluster | `cpu-forecast`, `Standard_DS11_v2` |
| Compute region | **West Europe**, as shown in the compute screenshot |
| Scaling configuration in guide | Minimum 0, maximum 1 node; 120-second idle scale-down |
| Observed compute state | Succeeded, 0 provisioned nodes at capture time |
| Training / inference experiments | `pjme-designer` / `pjme-inference` |
| Endpoint | `pjme-designer-ep`, Container Instance |

The required VM is a CPU instance with 2 vCPUs and 14 GB RAM, as specified in the brief. The VM name matches the requirement. However, the compute region differs from the required **North Europe**. The overview screenshot establishes the zero-node state but does not independently establish the minimum, maximum, or idle-time settings.

![Azure ML compute cluster showing Standard_DS11_v2, West Europe, and zero provisioned nodes](screenshots/screenshot-2026-11-27_15-03-24-brave-browser.png)

*Figure 1 — The `cpu-forecast` cluster. The location column records `westeurope`.*

## 3. Dataset and initial quality assessment

The source is [data/pjme-hourly.csv](data/pjme-hourly.csv). The [exploration notebook](notebooks/eda_preprdocessing.ipynb) contains descriptive statistics and column information. Additional local checks of the CSV confirm the following profile:

| Property | Result |
| --- | --- |
| Original rows | 145,366 |
| Columns | `Datetime`, `PJME_MW` |
| Earliest timestamp | `2002-01-01 01:00:00` |
| Latest timestamp | `2018-08-03 00:00:00` |
| Empty cells | 0 |
| Extra rows with repeated timestamps | 4 |
| Unique timestamps | 145,362 |
| Missing hourly timestamps | 30, relative to a continuous naive hourly grid |
| Mean demand | 32,080.22 MW |
| Minimum / maximum demand | 14,544 / 62,009 MW |
| Original chronological order | Not fully ascending |

An empty cell and a missing hour are different problems. Removing rows with missing values does not reconstruct an hour that has no row. The Designer workflow removes repeated timestamps and sorts the remaining records, but does not fill the 30 gaps.

The timestamps contain no timezone information. Consequently, the treatment of repeated local hours and daylight-saving transitions remains unresolved. Retaining the first repeated timestamp follows the chosen implementation, but does not establish whether that repeated hour was an erroneous observation.

## 4. Data ingestion and lake organization

The implementation guide places the uploaded CSV in the `landing` directory. Data Factory then uses the reusable binary dataset `ds_lake_binary`, connected through `AzureDataLakeStorage1`.

The dataset has two parameters:

| Parameter | Purpose | Connection expression |
| --- | --- | --- |
| `folder` | Select the source or destination directory | `@dataset().folder` |
| `file` | Select the filename | `@dataset().file` |

The container is fixed to `forecasting`. Parameterizing the directory and filename allows the same dataset to be used by the metadata activity, copy source, and copy destination.

![Data Factory binary dataset with parameterized folder and file paths](screenshots/screenshot-2026-11-27_14-43-24-brave-browser.png)

*Figure 2 — Reusable dataset configuration for the `forecasting` container.*

The pipeline contains **Check source file** followed by **Copy to raw**, connected through an on-success dependency. The metadata activity requests `Exists` and `Size` for `landing/pjme-hourly.csv`.

![Data Factory pipeline showing the metadata check and Copy to raw activity](screenshots/screenshot-2026-11-27_14-36-36-brave-browser.png)

*Figure 3 — Source-file metadata configuration and the ingestion activity sequence.*

The destination expression documented in the guide is:

```text
@concat('raw/', formatDateTime(utcNow(),'yyyy/MM/dd'))
```

The resulting layout used by the captured Designer configuration is:

```text
forecasting/
├── landing/
│   └── pjme-hourly.csv
└── raw/
    └── 2026/11/27/
        └── pjme-hourly.csv
```

The binary copy is intended to preserve the source file unchanged. It does not parse or validate the CSV schema. Likewise, requesting `Exists` and `Size` does not itself enforce `Exists = true` or `Size > 0`; an explicit condition would be needed for that validation gate. The provided screenshots show ingestion configuration, but do not include a successful ADF run log or a source/destination checksum comparison. The subsequent completed ML job supports successful access to its configured raw input.

## 5. Azure ML datastore and data loading

The datastore `forecast_lake` connects Azure ML to the storage container. It uses the **Azure Blob Storage** datastore type, as prescribed by the guide's account-key workaround for the learner subscription. The guide documents restricted role-assignment permissions; the screenshots do not independently verify the authentication settings or completed role assignments.

![Azure ML datastore list containing forecast_lake](screenshots/screenshot-2026-11-27_15-24-33-brave-browser.png)

*Figure 4 — The `forecast_lake` datastore is available in the workspace.*

The Designer pipeline loads the CSV through **Import Data** with:

```text
Data source: Datastore
Datastore:   forecast_lake
Path:        raw/2026/11/27/pjme-hourly.csv
```

![Designer Import Data component pointing to the dated raw CSV](screenshots/screenshot-2026-11-27_15-56-25-brave-browser.png)

*Figure 5 — Raw data import with parallel branches for cleaning and summary statistics.*

This route replaces the brief's dataset-on-canvas step with direct datastore import. A local [MLTable definition](data/MLTable) is also available, but the captured pipeline uses Import Data.

## 6. Data preparation and feature engineering

The training pipeline uses the following components in order:

| Component | Configuration and purpose |
| --- | --- |
| Summarize Data | Separate branch from Import Data for descriptive statistics |
| Clean Missing Data | Remove entire rows with missing values, according to the guide; the local CSV has no empty cells |
| Remove Duplicate Rows | Use `Datetime` as the key and retain the first occurrence |
| Edit Metadata | Convert `Datetime` to the DateTime type |
| Execute Python Script | Sort chronologically and generate six calendar features |
| Select Columns in Dataset | Keep all columns except `Datetime`; retain `PJME_MW` as the training label |

![Remove Duplicate Rows configured to retain the first record for each Datetime](screenshots/screenshot-2026-11-27_16-00-27-brave-browser.png)

*Figure 6 — Duplicate handling uses the timestamp as its key.*

The Python component contains the following code, also preserved in the implementation guide:

```python
import pandas as pd

def azureml_main(dataframe1=None, dataframe2=None):
    df = dataframe1.copy()
    df["Datetime"] = pd.to_datetime(df["Datetime"])
    df = df.sort_values("Datetime")
    df["Hour"] = df["Datetime"].dt.hour
    df["DayOfWeek"] = df["Datetime"].dt.dayofweek
    df["Month"] = df["Datetime"].dt.month
    df["Quarter"] = df["Datetime"].dt.quarter
    df["Year"] = df["Datetime"].dt.year
    df["DayOfYear"] = df["Datetime"].dt.dayofyear
    return df,
```

![Execute Python Script component with chronological sorting and calendar feature creation](screenshots/screenshot-2026-11-27_16-00-38-brave-browser.png)

*Figure 7 — Feature engineering code in the Designer pipeline.*

| Feature | Meaning |
| --- | --- |
| `Hour` | Hour of day, 0–23 |
| `DayOfWeek` | Day of week, Monday = 0 through Sunday = 6 |
| `Month` | Month, 1–12 |
| `Quarter` | Calendar quarter, 1–4 |
| `Year` | Calendar year |
| `DayOfYear` | Position within the year, 1–366 |

These features let the model learn recurring daily, weekly, and seasonal patterns. They are known for a requested timestamp without needing the target demand. No lagged demand or rolling average features are present in this Designer implementation.

## 7. Training configuration

The **Split Data** component sends 80% of rows to Train Model and the remaining 20% to Score Model. The captured settings are:

| Setting | Captured value |
| --- | --- |
| Splitting mode | Split Rows |
| Fraction in first output | `0.8` |
| Randomized split | **`True`** |
| Random seed | `0` |
| Stratified split | `False` |

![Split Data showing an 80 percent fraction and randomized splitting enabled](screenshots/screenshot-2026-11-27_16-04-04-brave-browser.png)

*Figure 8 — The draft configuration differs from the chronological split required by the brief.*

**Evaluation limitation:** the screenshot shows a randomized split in the draft. No completed-job parameter screenshot confirms a later correction. Sorting inside the Python component does not preserve a chronological holdout if Split Data subsequently randomizes the rows. The reported metrics therefore cannot be presented as verified performance on the latest 20% of the timeline. A corrective run should set **Randomized split = False** and record the train/test date boundaries.

The model is **Decision Forest Regression**, configured as follows:

| Hyperparameter | Captured value |
| --- | --- |
| Trainer mode | SingleParameter |
| Number of trees | 8 |
| Maximum tree depth | 32 |
| Minimum samples per leaf | 1 |
| Resampling method | Bagging Resampling |
| Target label | `PJME_MW` |

![Decision Forest Regression hyperparameters in Azure ML Designer](screenshots/screenshot-2026-11-27_16-04-00-brave-browser.png)

*Figure 9 — Decision Forest Regression configuration.*

Train Model receives the untrained forest and the first split output. Score Model receives the trained model and the second split output. Evaluate Model consumes the scored dataset. The job named `Pipeline-Created-on-11-27-2026` completed under the `pjme-designer` experiment.

## 8. Recorded evaluation results

The completed training job displays these metrics:

| Metric | Recorded value | Interpretation |
| --- | --- | --- |
| Mean absolute error (MAE) | **948.3512 MW** | Average absolute difference between prediction and observed demand |
| Root mean squared error (RMSE) | **1530.098 MW** | Error measure that gives greater weight to large misses |
| Coefficient of determination (R²) | **0.9435138** | Approximately 94.35% of test-target variance explained on the evaluated split |
| Relative absolute error | **0.1899326** | Absolute error normalized by the evaluator's reference error |
| Relative squared error | **0.05648621** | Squared error normalized by the evaluator's reference error |

![Completed training run with all five evaluation metrics](screenshots/screenshot-2026-11-27_16-24-21-brave-browser.png)

*Figure 10 — Metrics recorded by Evaluate Model in the completed training job.*

The results show a strong fit on the evaluated data. R² is not a percentage of predictions that are correct. The higher RMSE relative to MAE indicates that larger errors contribute appreciably to the squared-error measure.

The experiment does not establish future forecasting quality because the required chronological holdout is unverified. There is also no recorded comparison against same-hour-yesterday or same-hour-last-week predictions, no repeated temporal validation, and no error breakdown by season or demand peak. These are appropriate next evaluation steps before operational use.

## 9. Model registration and inference pipeline

The training output was prepared for reuse through **Train Model → Register data → Trained model**. In the completed inference screenshot, the saved trained-model asset is named **`forcastmodalv1`**, version 1. This is the name visible in the implementation, while `forecastingmodelv1` is the example name in the guide.

The generated inference pipeline reuses the preparation logic and the saved model:

```text
Web Service Input / Import Data
    → Apply Transformation (saved cleaning transformation)
    → Remove Duplicate Rows
    → Edit Metadata
    → Execute Python Script
    → Select Columns in Dataset
    → Score Model ← saved trained model
    → Web Service Output
```

The captured canvas also retains an Evaluate Model branch. The inference job completed under the `pjme-inference` experiment, demonstrating that the scoring pipeline executed successfully with its configured job input.

![Completed inference pipeline with saved model and preprocessing components](screenshots/screenshot-2026-11-27_16-59-17-brave-browser.png)

*Figure 11 — Completed inference job using `forcastmodalv1` and the same feature preparation.*

The Models registry subsequently contains **`amlstudio-pjme-designer-ep`**, version **1**, type **CUSTOM**, tagged `CreatedByAMLStudio: true`. This deployment-associated registry entry is distinct from the saved Designer trained-model asset.

![Registered custom model amlstudio-pjme-designer-ep version 1](screenshots/screenshot-2026-11-27_17-25-28-brave-browser.png)

*Figure 12 — Registered model details, including the originating job and North Europe asset URI.*

## 10. Endpoint deployment status

The completed inference job was used to initiate deployment of **`pjme-designer-ep`** with **Azure Container Instance**, following the Designer deployment route in the guide.

![Real-time endpoint deployment configured for Azure Container Instance](screenshots/screenshot-2026-11-27_17-02-36-brave-browser.png)

*Figure 13 — Deployment configuration for `pjme-designer-ep`.*

The available endpoint details show:

| Attribute | Captured value |
| --- | --- |
| Deployment state | **Transitioning** |
| Compute type | Container instance |
| Model ID | `amlstudio-pjme-designer-ep:1` |
| REST endpoint | `null` |
| Key-based authentication | Enabled |
| Application Insights enabled | `false` |

![Endpoint details showing Transitioning and a null REST endpoint](screenshots/screenshot-2026-11-27_17-11-23-brave-browser.png)

*Figure 14 — Deployment was in progress at capture time; endpoint readiness is not demonstrated.*

A completed inference pipeline job is separate from a successful request to a deployed service. No supplied screenshot shows a healthy endpoint or a returned prediction. Endpoint testing remains unverified.

The guide supplies the following example request for testing after deployment becomes healthy. Its input name and schema must be checked against the endpoint's Consume tab:

```json
{
  "Inputs": {
    "WebServiceInput0": [
      { "Datetime": "2018-07-15 14:00:00", "PJME_MW": 0 }
    ]
  },
  "GlobalParameters": {}
}
```

The `PJME_MW` value is a schema placeholder if that column is still required by preprocessing. The expected prediction field is `Scored Labels`; no measured response is claimed here. The example timestamp is a historical replay within the dataset period.

## 11. Data catalog and governance

| Catalog field | Project entry |
| --- | --- |
| Dataset | PJME hourly electricity demand |
| Project maintainer | Ilias ELGRACH, as identified in the Azure job/model screenshots |
| Source artifact | `data/pjme-hourly.csv`; upstream provenance and license are not documented in the supplied materials |
| Format and schema | CSV with header; `Datetime` and numeric `PJME_MW` |
| Granularity | Hourly observations, with gaps and repeated naive timestamps |
| Period | 1 January 2002 to 3 August 2018 |
| Raw storage path | `forecasting/raw/2026/11/27/pjme-hourly.csv` |
| Storage connection | Azure ML datastore `forecast_lake` |
| Transformations | Missing-row cleanup, timestamp deduplication, datetime conversion, sorting, calendar features |
| Consumers | Designer training and inference jobs; `pjme-designer-ep` deployment |
| Personal data in CSV | No personal identifiers present in the two-column demand dataset |
| Quality issues | 4 extra repeated-timestamp rows, 30 absent hours, timezone unspecified |
| Retention policy | Not specified in the supplied implementation |
| Lineage evidence | Dated input path, completed jobs, saved model asset, registered model version, screenshots |

The brief requires GDPR compliance and data governance. The supplied artifacts document a demonstration using aggregate electricity demand; they do not establish a completed compliance assessment for a fintech dataset.

The guide describes managed identities and storage roles, together with an account-key workaround for the training environment. Role assignments, a retention policy, and a formal access review are not evidenced by the screenshots. The compute location also differs from the required regional configuration. These items remain open in the project assessment.

The dated raw directory provides traceability, but a date-only path does not guarantee immutable storage or distinguish multiple ingestions on the same day. Preserving checksums, source provenance, and a unique ingestion identifier would improve reproducibility. No credentials are included in this report.

## 12. Assessment against the brief

| Requirement | Result supported by the supplied artifacts |
| --- | --- |
| ADF ingestion pipeline | Metadata and copy activities configured; successful ADF execution log not supplied |
| Dated raw layer | `raw/2026/11/27/pjme-hourly.csv` configured in the completed ML workflow |
| CSV structure and quality checks | Local schema, statistics, missing values, repeated timestamps, and hourly gaps inspected; ADF schema validation not shown |
| Azure ML datastore | `forecast_lake` present and selected by Import Data |
| Required compute VM | `Standard_DS11_v2` shown |
| North Europe for all resources | Workspace model URI indicates North Europe; compute screenshot shows West Europe |
| Autoscale: minimum 0, maximum 1 | Documented in the guide; zero-node state shown, full scaling settings not captured |
| Cleaning and feature engineering | Components and Python code present; training job completed |
| Chronological 80/20 split | Not demonstrated; captured draft has randomized splitting enabled |
| Training, scoring, evaluation | Completed job with five recorded metrics |
| Model registration | Saved model used in inference; deployment-associated custom model version 1 visible in Models |
| Inference pipeline | Completed job shown |
| Endpoint prediction test | Deployment initiated; healthy state and successful response not supplied |
| Governance and documentation | Catalog provided here; access controls, retention, and compliance assessment remain unverified |

## 13. Reproduction and remaining work

The [implementation guide](azure_forecasting_designer_guide_implementation.md) provides the detailed portal procedure. To reproduce and strengthen this experiment:

1. Upload the supplied CSV into `forecasting/landing/`, configure the parameterized ADF dataset, and copy into a dated `raw` directory. Capture the successful run and validate the destination file.
2. Configure `forecast_lake` and a `Standard_DS11_v2` cluster in the required North Europe region. Record the minimum 0 / maximum 1 scaling settings.
3. Rebuild the Designer components described above, using the raw path for the new ingestion date and the feature script in this report.
4. Set Split Data to **0.8 with Randomized split = False**. Verify chronological train/test boundaries, then submit training and preserve the new evaluation metrics.
5. Compare the chronological evaluation against simple daily and weekly demand baselines. Resolve timezone handling before interpreting repeated timestamps as invalid duplicates.
6. Register the selected model, create and run the inference pipeline, then verify deployment health and save an actual request/response example.
7. Record access controls, retention decisions, and data provenance. Follow the guide's cleanup procedure for temporary endpoints and unused compute; cleanup is not evidenced in the supplied screenshots.

The current artifacts demonstrate a working Designer training and inference workflow with recorded regression results. Chronological reevaluation, regional alignment, and a successful endpoint test are the principal remaining steps for validating the full forecasting deliverable.

## 14. Repository contents

| Path | Purpose |
| --- | --- |
| [README.md](README.md) | Project report with selected, captioned screenshots |
| [azure_ml_forecasting_pipeline.md](azure_ml_forecasting_pipeline.md) | Original project requirements |
| [azure_forecasting_designer_guide_implementation.md](azure_forecasting_designer_guide_implementation.md) | Implementation procedure and optional script appendix |
| [data/pjme-hourly.csv](data/pjme-hourly.csv) | Local source dataset |
| [data/MLTable](data/MLTable) | Alternative tabular data definition |
| [notebooks/eda_preprdocessing.ipynb](notebooks/eda_preprdocessing.ipynb) | Initial data exploration; its CSV path is local to the original machine |
| [screenshots/](screenshots/) | Original Azure evidence images; selected images are embedded above |
