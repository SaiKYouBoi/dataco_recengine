# Simplified Azure Forecasting Setup (PJME), Designer version

A follow-along version of your brief and implementation guide: hourly electricity demand, North Europe, mostly point-and-click in the Azure portal. Step 5 builds the training in the Azure ML Designer. The script route (Cloud Shell and `train.py`) is kept at the end as an optional appendix.

## The big picture

You will do 6 things, in order:

1. Create 3 Azure resources (storage, Data Factory, ML workspace)
2. Upload the CSV and set permissions
3. Copy the CSV into `/raw/YYYY/MM/DD/` with Data Factory
4. In Azure ML: create the compute cluster and the datastore
5. Build the training pipeline in the Designer (cleaning, features, split, train, evaluate), register the model, create the inference pipeline, deploy it and test it
6. Fill in the data catalog

**What I simplified, and why**

| Your brief | In this guide |
| --- | --- |
| Designer modules (Clean Missing Data, Remove Duplicates, Edit Metadata, Execute Python Script, Split Data, Train, Score, Evaluate) | Used as in the brief, loading the CSV with **Import Data**. The Designer has no real forecasting algorithm, so the model is regression on calendar features. It is weaker than the appendix script, which also uses yesterday's and last week's demand. |
| Create inference pipeline | Step 5.5. Classic prebuilt components can't deploy to managed online endpoints, so you deploy to Container Instance or AKS. |
| Purview, Bicep, private networking, batch endpoints, ADF polling | Left out. Add them later if needed. |
| 2 to 4 node cluster | Your final resource table wins: `Standard_DS11_v2` (or `Standard_D11_v2`), min 0, max 1 |

**Assumptions to keep in mind**

- The data is electricity demand (`PJME_MW`), not fintech consumption. The steps are the same; the data contract would change.
- Timestamps have no timezone. This guide treats them as naive local time, so results are **provisional**.
- Your profile found 4 repeated timestamps and about 30 missing hours. The Designer pipeline removes the repeated timestamps. The missing hours are absent rows, so calendar features don't need them.
- On a training subscription you get one pre-made resource group (here `elgrach-ilias`) and a custom learner role. You can't create resource groups or assign roles, so use your own group name wherever this guide shows `rg-forecast-dev-ne`.
- The subscription's dedicated core quota is shared, and it was full (20 of 20 cores used) when we checked. If Studio's **Quota** page shows 0 cores available, your cluster or endpoint can't start and runs sit in *Preparing*. Free unused compute or ask your trainer.
- Cloud Shell has no storage attached, and a school subscription can delete or reset resources. Keep local copies of your files and see *Saving your work* near the end.

## Step 1: Create the resources (Azure portal)

Use region **North Europe** for everything. Names below are suggestions.

1. **Resource group:** use the one you were given (here `elgrach-ilias`). You can't create new ones, so don't make `rg-forecast-dev-ne`.
2. **Storage account:** `stforecastdev` (lowercase, globally unique). On the *Advanced* tab, turn on **Hierarchical namespace**. This makes it ADLS Gen2 and **can't be changed later**. If the account's Overview later shows it as *Disabled*, delete the account and recreate it.
3. **Data Factory:** `adf-forecast-dev-ne`, version V2.
4. **Azure Machine Learning workspace:** in the portal open the Azure Machine Learning page and click **Create**. Use your resource group, **North Europe**, and a name such as `mlw-forecast-dev-ne3`. Let the portal create its own storage, Key Vault and Application Insights. They appear in the same resource group with generated names like `mlwforecastdev…`. If you delete a workspace and recreate it with the same name, creation can fail because the deleted name stays reserved for a while. Use a new name (`…-ne2`, `…-ne3`) and update your commands.

## Step 2: Upload the CSV and set permissions

1. Storage account → **Storage browser** → **Blob containers** → **+ Add container**. Name it `forecasting` and click **Create**. It doesn't exist until you make it.
2. Open `forecasting` → **+ Add directory** → `landing`. Open `landing` → **Upload** → select `pjme-hourly.csv`. (Data Factory can't read a file on your laptop, so this is your "source".)
3. Storage account → **Access control (IAM)** → **Add role assignment** → **Storage Blob Data Contributor**. Assign it to:
    - **Yourself**
    - The **Data Factory** managed identity (select *Managed identity* → Data Factory)
    - The **Azure ML workspace** managed identity
    - The **compute cluster** identity (add this after Step 4)

Role assignments can take a few minutes to take effect. If a later step fails with a 403 error, this step is the usual cause.

**If Add role assignment is greyed out:** your account has a custom learner role (here `Apprenant-DataML-Formation`) that can't assign roles. Ask your trainer to make the assignments above. For training only, you can use the storage account key instead (**Security + networking → Access keys → key1**): choose *Account key* authentication when you create the Data Factory linked service (Step 3) and the Azure ML datastore (Step 4). Don't do this with real data. A job can still fail with 403 if the compute identity has no role, and then your trainer needs to assign it.

## Step 3: Ingest with Data Factory

Open **Data Factory Studio**. Linked services live under **Manage**; datasets and pipelines are under **Author**.

1. **Linked service** (**Manage** → **Linked services** → **+ New**): choose *Azure Data Lake Storage Gen2* → Continue. Select the storage account `stforecastdev`. For authentication use *System-assigned managed identity* (or *Account key* if you couldn't get the roles). Click **Test connection**, then **Create**.
2. **Dataset** (**Author** → **+** next to Factory Resources → **Dataset**): choose *Azure Data Lake Storage Gen2* → **Binary**. Name it `ds_lake_binary`, pick the linked service, leave the path empty, click **OK**. Then:
    - **Parameters** tab → **+ New** twice: `folder` and `file` (both String). That is two parameters, not three.
    - **Connection** tab, file path: **Container** = `forecasting` (Browse works here, or type it). **Directory** → *Add dynamic content* (or Alt+Shift+D) → `@dataset().folder`. **File** → *Add dynamic content* → `@dataset().file`. Don't use Browse for Directory or File: it hard-codes a path and the dataset stops being reusable.
3. **Pipeline** (**Author** → **Pipelines** → **New pipeline**) named `pl_ingest_pjme`, with two activities:
    - **Get Metadata** (Activities → General). Rename it `Check source file`. **Settings** tab: Dataset `ds_lake_binary`; under *Dataset properties* type `landing` in **folder** and `pjme-hourly.csv` in **file**; under *Field list* add *Exists* and *Size*.
    - **Copy data** (Activities → Move and transform). Rename it `Copy to raw`, and drag the green on-success connector from Check source file to it. **General** tab: Retry `3`, Retry interval `60`. **Source** tab: Dataset `ds_lake_binary`, folder `landing`, file `pjme-hourly.csv`. **Sink** tab: Dataset `ds_lake_binary`; folder = *Add dynamic content* → `@concat('raw/', formatDateTime(utcNow(),'yyyy/MM/dd'))`; file `pjme-hourly.csv`. Leave *Copy behavior* empty.
4. Click **Validate**, then **Debug** (watch the **Output** tab until both activities show *Succeeded*), then **Publish all**.

Check the result: Storage browser → `forecasting/raw/2026/11/26/pjme-hourly.csv` (using the date you ran it). That's your timestamped raw copy. Don't edit it.

If Validate says *No value provided for parameter folder* (or *file*) on Check source file, that activity's own dataset properties are empty. Get Metadata, Copy Source and Copy Sink each need their own `folder` and `file` values.

## Step 4: Azure ML setup (Studio)

Open [ml.azure.com](https://ml.azure.com) and select your workspace.

**Check the subscription quota first.** In Studio open **Quota**. The subscription shares a pool of dedicated cores (20 when we checked). If it shows 0 cores available, a cluster node can't start, and every run waits in *Preparing*. Stop or delete unused compute instances, cancel stuck runs, delete test endpoints, or ask your trainer to free cores or raise the quota.

**Compute cluster**

- **Compute → Compute clusters → New**
- Location: North Europe · Dedicated · CPU · `Standard_DS11_v2`
- Name `cpu-forecast` · Minimum nodes **0** · Maximum nodes **1** · Idle seconds before scale down 120
- Once created, copy its managed identity into the Step 2 role assignment.

If `Standard_DS11_v2` isn't offered, pick `Standard_D11_v2`: it has the same 2 vCPUs and 14 GB RAM. If neither shows, you may not have quota in North Europe. Check the quota page and request an increase.

**Datastore**

- **Data → Datastores → + Create**
- Name `forecast_lake` · type **Azure Blob Storage** · subscription and storage account `stforecastdev` · blob container `forecasting` · authentication **Account key** (paste **key1** from the storage account's **Security + networking → Access keys**)
- Don't pick the *Azure Data Lake Storage Gen2* type here. It only offers *Service principal* (an app registration your learner role can't create) or identity-based access, with no *Account key* option. The Blob type works on the same storage account.

The datastore points at the whole container; `raw/` is just a path inside it. The account key is for training only, never for real data. If your trainer gives you the Step 2 role assignments, identity-based authentication is the better choice. If the key is rejected or a run later fails with "Failed to mount URI", recopy key1 with the copy button (a stray space or missing character breaks it) and update the datastore.

You don't need a data asset for the Designer route. Step 5.1 loads the CSV with the **Import Data** component.

## Step 5: The same training in the Designer (alternative)

Microsoft keeps supporting the classic prebuilt components but adds no new ones, and they can't be mixed with custom components. The Designer has no real forecasting algorithm, so this is regression on calendar features (hour, day of week, month and so on). Before you start, cancel any stuck run: the cluster has only one node.

### 5.1 Get the data in

Easiest: use the **Import Data** component. In the Designer, open the **Components** tab, search `Import Data` and drag it onto the canvas. Set data source *Datastore*, datastore `forecast_lake`, path `raw/2026/11/26/pjme-hourly.csv` (use your own date), CSV with *header* ticked.

Alternative: a data asset of type **Table (mltable)**. It must point to a **folder** that holds a file named `MLTable`. A bare CSV gives the error "Path must point to a single folder". Upload these two files to `forecasting/designer/pjme` in Storage browser: a copy of `pjme-hourly.csv` and a plain text file named exactly `MLTable` (no extension):

```yaml
type: mltable
paths:
  - file: ./pjme-hourly.csv
transformations:
  - read_delimited:
      delimiter: ','
      encoding: utf8
      header: all_files_same_headers
```

Then **Data → Data assets → + Create**: name `pjme_table`, type *Table (mltable)*, *From Azure storage*, datastore `forecast_lake`, path `designer/pjme` (the folder, not a file). If the Designer's Data tab still says "No data assets found", use Import Data.

### 5.2 Build the pipeline

**Designer** → under *Classic prebuilt*, choose *Create a new pipeline using classic prebuilt components* and name it `pjme-forecast-designer`. Drag each component from the Components tab. Connect an output (bottom circle) to the next input (top circle). In column selectors, always click **Save**.

1. **Summarize Data:** a side branch from the data. No settings.
2. **Clean Missing Data:** input from the data. Columns: all. Cleaning mode: *Remove entire row*. The data has no empty cells (the missing hours are absent rows), so this changes nothing. Use the left output.
3. **Remove Duplicate Rows:** key column `Datetime`, tick *Retain first duplicate row*.
4. **Edit Metadata:** column `Datetime`, data type *DateTime*.
5. **Execute Python Script:** connect to the first input only. Paste the script below. Use the left output.
6. **Select Columns in Dataset:** *With rules*, begin with all columns, **exclude** `Datetime`. (The new columns don't exist in the Designer's metadata until a first run, so a by-name list won't show them.)
7. **Split Data:** *Split Rows*, fraction `0.8`, and **untick Randomized split**. That keeps the order, so the last 20% of the timeline is the test set.
8. **Decision Forest Regression:** defaults are fine.
9. **Train Model:** left input = the model, right input = Split Data's **left** output. Label column `PJME_MW`.
10. **Score Model:** left input = the trained model, right input = Split Data's **right** output.
11. **Evaluate Model:** left input = Score Model.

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

```text
Data → Clean Missing Data → Remove Duplicate Rows → Edit Metadata
     → Execute Python Script → Select Columns → Split Data
Data → Summarize Data  (side branch)

Decision Forest Regression ──► Train Model (left)
Split Data (left output)   ──► Train Model (right)
Train Model                ──► Score Model (left)
Split Data (right output)  ──► Score Model (right)
Score Model                ──► Evaluate Model (left)
```

### 5.3 Run it and read the results

Click **Save**, then **Configure & Submit**. Create the experiment `pjme-designer` and choose compute `cpu-forecast`. The first run is slow. When it finishes, right-click **Evaluate Model → Preview data**:

- *Relative absolute error*: below 1 means better than always predicting the average. Closer to 0 is better.
- *Coefficient of determination*: closer to 1 is better.
- *Mean absolute error*: in megawatts (average demand is about 32,000 MW).

The Designer has no "same hour yesterday" baseline, so judge the model by these numbers. No performance numbers have been measured yet. Whatever you get is the real answer.

### 5.4 Register the model

Right-click **Train Model → Register data → Trained model** and name it `forecastingmodelv1`. It is saved in the workspace and appears under **Data → Data assets**, not under Models. You don't strictly need it for the next step.

### 5.5 Inference pipeline and deployment

1. Open the **completed** run: Designer → **Pipeline jobs** (not the drafts tab). Every component must be green. In the toolbar click **Create inference pipeline → Real-time inference pipeline**. If you don't see it, look in the `...` menu or widen the window.
2. Check the new draft: Web Service Input → preparation → Execute Python Script → the trained model (`MD-xxxx`) → Score Model → Web Service Output.
3. Open **Select Columns in Dataset** and make sure the pipeline no longer needs `PJME_MW` (exclude it). If the Designer then complains, keep `PJME_MW` and send a dummy value when you test.
4. Click **Save**, then **Configure & Submit** (experiment `pjme-inference`, compute `cpu-forecast`) and wait until everything is green.
5. Click **Deploy → Deploy new real-time endpoint** and name it `pjme-designer-ep`. Classic prebuilt components can't be deployed to managed online endpoints, so choose **Container Instance** (for testing) or **AKS** (about 15 minutes to create). The endpoint needs free cores: if the subscription quota shows 0 available, the deployment fails until cores are freed.
6. Open **Endpoints → Real-time endpoints**, wait for *Healthy*, then use the **Test** tab. The **Consume** tab shows the exact request format. The usual shape is:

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

The response contains a *Scored Labels* value: the predicted demand in MW. The CSV ends in August 2018, so this is a historical replay, not a live feed. **Delete the endpoint** afterwards, because it bills while it exists.

### 5.6 Keep your work

The Designer saves progress as a pipeline draft (Designer → **Pipeline drafts**), and every submitted run is stored as a pipeline job that you can **Clone** into a new draft. I found no export for classic prebuilt pipelines, so keep a screenshot of the full canvas and the Python script in a local file.

## Step 6: Data governance

This CSV contains no personal data. For this project, keep the data in North Europe, grant access only through the role assignments above, and keep the catalog entry below with the project (or as a description and tags on your data asset). Using real fintech data would need a fresh privacy review, because a region choice alone doesn't establish GDPR compliance.

| Catalog field | Entry |
| --- | --- |
| Dataset | PJME hourly demand |
| Owner | (your name / team) |
| Source | Supplied CSV, `pjme-hourly.csv` |
| Columns | `Datetime` (naive timestamp, hourly), `PJME_MW` (megawatts) |
| Period | 2002-01-01 to 2018-08-03 |
| Location | `forecasting/raw/YYYY/MM/DD/` in North Europe |
| Personal data | None |
| Known issues | 4 repeated timestamps, ~30 hourly gaps, timezone unconfirmed |
| Retention | (to be agreed with the data owner) |
| Consumers | `forecastingmodelv1` model and the `pjme-designer-ep` endpoint |

## Saving your work (school account)

A school subscription can delete or reset resources, and Cloud Shell forgets its files. This is what survives:

| Item | Survives overnight? |
| --- | --- |
| This guide | Yes |
| Workspace, datastore, data assets, compute cluster, saved Designer drafts, submitted runs | Yes, unless the resource group or workspace is deleted. Ask your trainer when `elgrach-ilias` is cleaned up. |
| Storage account, CSV, Data Factory pipeline | Yes, same condition |
| Cloud Shell files (`~/forecast`) | No, because Cloud Shell has no storage attached |
| An unsaved Designer canvas | No. Click **Save** often |
| The storage account key | It can't be read back later. Recopy it from **Access keys** |

**Before you stop**

1. **Designer:** click **Save** and check that the pipeline appears under **Designer → Pipeline drafts**. If there is no Save button, submit the pipeline once. Tomorrow open the run under **Pipeline jobs** and click **Clone**.
2. **Keep local copies:** the Designer Python script, `MLTable`, `pjme-hourly.csv` and, if you use the appendix, `env.yml`, `job.yml` and `src/train.py`. In Cloud Shell use **Manage files → Download**.
3. **Screenshot** the full Designer canvas and each component's settings panel.
4. **Write a settings file** with the names and settings you chose (never the storage key):

```text
Resource group: elgrach-ilias      Workspace: mlw-forecast-dev-ne3
Storage: stforecastdev, container forecasting (landing, raw/YYYY/MM/DD, designer/pjme)
Datastore: forecast_lake (Azure Blob Storage, account key)   Compute: cpu-forecast
Data assets: pjme_table (mltable, optional), pjme_raw:1 (file, appendix only)
Designer pipeline: pjme-forecast-designer, experiment pjme-designer
Model names: forecastingmodelv1 (Designer), pjme-consumption-forecast (appendix script)
Endpoints: pjme-designer-ep, pjme-forecast-ep
```

5. **Cancel stuck runs and delete endpoints.** Both hold cores and cost money.

**Optional: export templates.** Resource group → **Automation → Export template** downloads a ZIP (it needs permission). Data Factory: **Manage → ARM template → Export ARM template**, or open the pipeline's `{}` code view and copy the JSON. A template holds resource definitions only. It does not hold the CSV, secrets or Designer drafts. To import one: **Deploy a custom template → Build your own template in the editor → Load file** and choose `template.json` (extract the ZIP first). Don't import the Azure ML workspace from a template: that deployment failed twice for us. Delete the `Microsoft.MachineLearningServices` resource from the template and create the workspace by hand.

**Resuming tomorrow:** open the workspace in Studio. If it is gone, create it again under a new name (Step 1) and redo Step 4 (cluster, datastore). Then rebuild or clone the Designer pipeline.

## Final checklist and clean-up

- [ ] The raw file is in `raw/YYYY/MM/DD/` and unchanged
- [ ] The datastore `forecast_lake` (Azure Blob Storage type) exists
- [ ] The cluster is set to min 0 / max 1, scales back to 0 when idle, and the subscription still has free cores
- [ ] The Designer pipeline ran and Evaluate Model shows results
- [ ] The model is registered as `forecastingmodelv1`
- [ ] The endpoint test returned a prediction
- [ ] The catalog table is filled in
- [ ] Endpoints and unused compute are deleted, and local copies and the settings file are saved

**Delete the endpoint when you are done testing** (Endpoints → select → Delete). It bills while it exists, even with no traffic. The training cluster costs nothing at 0 nodes.

## If something fails

| Symptom | Likely cause and fix |
| --- | --- |
| `AuthorizationFailed` naming a resource group that doesn't exist (such as `rg-forecast-dev-ne`) | Wrong resource group name. Use your real one (`elgrach-ilias`) in `az configure` |
| Add role assignment is greyed out | Your learner role can't assign roles. Ask your trainer, or use the account-key workaround in Step 2 |
| Datastore form only offers *Service principal* | You chose the ADLS Gen2 type. Recreate the datastore as **Azure Blob Storage** with *Account key* |
| `Failed to mount URI ... UriMountSession.Exception` | The run can't read the storage. Fix the datastore authentication (recopy key1) or ask for the Storage Blob Data role |
| 403 or "authorization" error in the copy or a run | Missing **Storage Blob Data Contributor** role, or it hasn't propagated yet (wait a few minutes) |
| Validate says "No value provided for parameter folder" or "file" | Fill in the dataset properties of Get Metadata, Copy Source and Copy Sink |
| Cluster won't create, or a run stays in *Preparing* | No quota for the VM size, or the subscription has 0 free cores (Studio → Quota), or another run holds the single node, or the image is still building (10 to 20 minutes) |
| Workspace deployment ends in state `Failed`, or the workspace is not found | A deleted workspace's name can stay reserved. Open Resource groups → Settings → Deployments → Operation details for the inner error, then create the workspace by hand under a new name. Don't import it from a template |
| mltable wizard says "Path must point to a single folder" | Point it at a folder that contains a file named `MLTable`, or use Import Data (Step 5.1) |
| Designer Data tab says "No data assets found" | Use the Import Data component instead |
| "Create inference pipeline" is missing | It only appears on a **completed** pipeline job (Designer → Pipeline jobs), built from classic prebuilt components that include Train Model. Check the `...` menu |
| Designer deploy offers no managed online endpoint | Classic prebuilt components can't use one. Choose Container Instance or AKS |
| Endpoint test returns a schema or missing-column error | Compare your request with the Consume tab |
| `az ml ...` asks for `--resource-group` or `--workspace-name` (appendix) | Cloud Shell lost its defaults. Run `az configure --defaults ...` again |
| `bash: syntax error near unexpected token newline` (appendix) | You typed a placeholder in angle brackets. Replace it, brackets included, with the real name |
| `cd: ~/forecast: No such file or directory` (appendix) | Cloud Shell was reset. Create the three files again |
| A file looks broken after pasting (appendix) | Parentheses or placeholder text were pasted with the contents, or `EOF` isn't alone on its line. Run `cat` on the file, delete it with `rm` and paste it again |
| Job fails with "Image ... does not exist in registry" (appendix) | Wrong base image tag. Use `mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04`, or replace the `environment:` block with `environment: azureml:` plus the name of a curated scikit-learn environment (starts with `AzureML-`) and `@latest` |
| Job fails with `No module named mlflow` (appendix) | The curated environment lacks mlflow. Start the command with `pip install "mlflow<3" azureml-mlflow && ` |
| Job fails at the end with a 404 on `/api/2.0/mlflow/logged-models` (appendix) | MLflow 3 is installed. Pin `"mlflow<3"` in `env.yml` |
| `az ml job create --stream` ends with `binascii.Error: Incorrect padding` (appendix) | The log streaming crashed, but the job was submitted. Follow it in Studio → Jobs and don't resubmit |
| No model in the registry (appendix) | The model didn't beat the baselines. Look at the metrics |

## Appendix: the script route (optional, replaces Step 5)

The Designer's model only uses calendar features. This route runs one Python script on the cluster, uses yesterday's and last week's demand as extra features, and only registers the model if it beats two simple baselines. It needs Cloud Shell (or the Studio **Create job** wizard).

### A1. Create a data asset

**Data → Data assets → Create**: name `pjme_raw`, version 1, type **File (uri_file)**, *From Azure storage*, datastore `forecast_lake`, path `raw/2026/11/26/pjme-hourly.csv` (your actual date).

### A2. Create the three files in Cloud Shell

Open **Azure Cloud Shell** (Bash) from the `>_` icon in the portal toolbar. If it asks about storage, *No storage account required* is fine, but your files are then deleted when the session resets. Paste each file's contents between a `cat` line and `EOF`. Keep the quotes around `'EOF'`, because they stop Cloud Shell from changing characters such as `${{ }}`:

```bash
mkdir -p ~/forecast/src && cd ~/forecast
cat > env.yml << 'EOF'
name: forecast-env
channels:
  - conda-forge
dependencies:
  - python=3.10
  - pip
  - pip:
      - pandas
      - scikit-learn
      - "mlflow<3"
      - azureml-mlflow
EOF
```

Do the same for `job.yml` and `src/train.py` (use `cat > src/train.py << 'EOF'`). Paste the real file contents and nothing else: no parentheses, no `<` or `>` placeholders, and `EOF` alone on its last line. Then run `ls -R ~/forecast` to confirm all three files exist, and `cat env.yml` to check what was written.

MLflow is pinned below version 3 on purpose. Version 3 saves the model through a "logged models" API that the Azure ML tracking server doesn't support, and the job then fails at the last step with a 404 on `/api/2.0/mlflow/logged-models`.

**`job.yml`**

```yaml
$schema: https://azuremlschemas.azureedge.net/latest/commandJob.schema.json
display_name: pjme-train
experiment_name: pjme-forecast
code: ./src
command: python train.py --data ${{inputs.pjme}}
inputs:
  pjme:
    type: uri_file
    path: azureml:pjme_raw:1
environment:
  image: mcr.microsoft.com/azureml/openmpi4.1.0-ubuntu20.04
  conda_file: env.yml
compute: azureml:cpu-forecast
```

**`src/train.py`**

```python
import argparse

import mlflow
import mlflow.sklearn
import numpy as np
import pandas as pd
from sklearn.ensemble import HistGradientBoostingRegressor
from sklearn.metrics import mean_absolute_error, mean_squared_error

FEATURES = ["hour", "dayofweek", "month", "quarter", "year", "dayofyear",
            "lag_24", "lag_168", "roll_24_mean"]

parser = argparse.ArgumentParser()
parser.add_argument("--data", required=True)
args = parser.parse_args()

# 1. Load and validate (Summarize Data / Edit Metadata)
df = pd.read_csv(args.data)
assert {"Datetime", "PJME_MW"} <= set(df.columns), "Unexpected columns"
df["Datetime"] = pd.to_datetime(df["Datetime"])
df = df.dropna()
print(df.describe())

# 2. Clean: sort, one row per timestamp, hourly, interpolate short gaps
series = df.groupby("Datetime")["PJME_MW"].mean().sort_index()
series = series.asfreq("h").interpolate(limit=3)

# 3. Features (everything is known 24 hours before the target hour)
d = pd.DataFrame({"y": series})
idx = d.index
d["hour"] = idx.hour
d["dayofweek"] = idx.dayofweek
d["month"] = idx.month
d["quarter"] = idx.quarter
d["year"] = idx.year
d["dayofyear"] = idx.dayofyear
d["lag_24"] = series.shift(24)
d["lag_168"] = series.shift(168)
d["roll_24_mean"] = series.shift(24).rolling(24).mean()
d = d.dropna()
d[FEATURES] = d[FEATURES].astype("float64")

# 4. Temporal split: first 80% train, last 20% test (no shuffling)
cut = int(len(d) * 0.8)
train, test = d.iloc[:cut], d.iloc[cut:]
print(f"train: {train.index.min()} -> {train.index.max()}")
print(f"test:  {test.index.min()} -> {test.index.max()}")

# 5. Train and score
model = HistGradientBoostingRegressor(max_iter=300, learning_rate=0.1, random_state=42)
model.fit(train[FEATURES], train["y"])
pred = model.predict(test[FEATURES])

# 6. Evaluate against two simple baselines
def metrics(y, p):
    return {
        "mae": float(mean_absolute_error(y, p)),
        "rmse": float(np.sqrt(mean_squared_error(y, p))),
        "wape": float(np.abs(y - p).sum() / np.abs(y).sum()),
    }

results = {}
for name, p in [("model", pred),
                ("same_hour_yesterday", test["lag_24"]),
                ("same_hour_last_week", test["lag_168"])]:
    for k, v in metrics(test["y"], p).items():
        results[f"{name}_{k}"] = v

print(results)
mlflow.log_metrics(results)

# 7. Register only if the model beats the best baseline
best_baseline = min(results["same_hour_yesterday_mae"], results["same_hour_last_week_mae"])
passed = results["model_mae"] < best_baseline
print("Beats baselines:", passed)

mlflow.sklearn.log_model(
    model,
    artifact_path="model",
    input_example=train[FEATURES].head(3),
    registered_model_name="pjme-consumption-forecast" if passed else None,
)
```

### A3. Set your defaults, check access and run it

Use your own resource group and workspace names, written exactly as they appear, with no `<` or `>` characters. The `az resource list` output shows the real workspace name (type `Microsoft.MachineLearningServices/workspaces`):

```bash
az account set --subscription "formation-devops-simplon"
az extension add -n ml -y
az resource list -g elgrach-ilias -o table
az configure --defaults group=elgrach-ilias workspace=mlw-forecast-dev-ne3
```

Check that all three of these print a name instead of an error:

```bash
az ml workspace show --query name -o tsv
az ml compute list -o table
az ml data show --name pjme_raw --version 1 --query name -o tsv
```

If they fail with `AuthorizationFailed` naming `rg-forecast-dev-ne`, the resource group name is wrong. Then run the job from the `forecast/` folder:

```bash
cd ~/forecast
az ml job create -f job.yml --query name -o tsv
```

This prints the run name and returns. Follow the run in **Studio → Jobs → `pjme-forecast`**. Don't add `--stream`: the log streaming can crash with `Incorrect padding` even though the job was submitted, and running the command again creates a duplicate. The first run is slow (10 to 20 minutes) because the cluster starts from zero nodes and builds the environment. If the status stays on *Preparing* much longer, check three things: the subscription quota (0 cores available), other jobs queued on the single node, and the image build log under **Outputs + logs**.

**Or run the same job in Studio, without the CLI.** Save `train.py` on your computer inside a folder named `src`, then:

1. **Jobs** → **+ Create** → **Command job**. Experiment name `pjme-forecast`.
2. **Code:** upload the `src` folder.
3. **Command:** `pip install "mlflow<3" azureml-mlflow && python train.py --data ${{inputs.pjme}}`
4. **Inputs:** add an input named `pjme`, type *File*, source *Data asset* `pjme_raw`, version `1`.
5. **Environment:** *Curated environments* → search `sklearn` → pick a recent CPU one.
6. **Compute:** *Compute cluster* → `cpu-forecast`.
7. **Review + Create** → **Submit**.

### A4. Check the results

In Studio → **Jobs** → `pjme-forecast` → your run:

- **Metrics** tab: compare `model_mae` with the two baselines. Lower is better.
- **Outputs + logs** → `user_logs/std_log.txt`: confirms the train and test date ranges.
- **Models** (left menu): `pjme-consumption-forecast` appears **only if** the model beat both baselines. If it's missing, the model didn't pass. Try more history features before deploying anything.

### A5. Deploy and test the real-time endpoint

1. **Models** → `pjme-consumption-forecast` → **Deploy → Real-time endpoint**
2. Endpoint name `pjme-forecast-ep`. Because this is an MLflow model, no scoring script or environment is needed.
3. Pick the smallest CPU VM your quota allows, with 1 instance. The training cluster can't be used for this. Online endpoints have their own always-on VM, and it needs free cores: if the subscription quota shows 0 cores available, the deployment fails until cores are freed.
4. Once deployment shows *Succeeded*: **Endpoints → pjme-forecast-ep → Test** and paste:

```json
{
  "input_data": {
    "columns": ["hour", "dayofweek", "month", "quarter", "year", "dayofyear", "lag_24", "lag_168", "roll_24_mean"],
    "index": [0],
    "data": [[14, 2, 7, 3, 2018, 190, 35000, 34000, 32000]]
  }
}
```

You should get one predicted MW value back. In real use, the caller builds each row for the hour it wants to predict:

- `lag_24`: demand at that same hour one day earlier
- `lag_168`: demand at that same hour one week earlier
- `roll_24_mean`: average demand of the 24 hours ending 24 hours before the target

Delete the endpoint when you are done testing.
