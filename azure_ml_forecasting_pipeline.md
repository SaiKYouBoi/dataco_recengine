# End-to-End Data & Machine Learning Pipeline on Microsoft Azure

## Project Context

As a Data Developer at a fintech company, you are responsible for designing an end-to-end data and Machine Learning pipeline on Microsoft Azure to build a **consumption forecasting system**.

The project relies on:

- **Azure Data Factory** for data ingestion and orchestration
- **Azure Data Lake Storage Gen2** for storage
- **Azure Compute** for running workloads
- **Azure Machine Learning** for preprocessing, model training, and evaluation

All of this must comply with **GDPR** requirements.

---

## Step 1: Data Ingestion

- Create a pipeline in Azure Data Factory
- Configure a **Copy Data** activity to load the CSV files from the source
- Validate the format and structure of the files
- Store the data in Azure Data Lake Storage Gen2

## Step 2: Data Lake Organization

- Create the folder `/raw/YYYY/MM/DD/` for raw, unmodified data with timestamping

## Step 3: Azure Machine Learning Configuration

- Create or access the Azure ML workspace
- Configure a **Datastore** pointing to the `/raw/` folder of the Data Lake
- Create a **compute cluster** for training (e.g., StandardDS3v2, 2-4 nodes)

## Step 4: Dataset Creation

- In Azure ML Studio, go to **Data → Datasets → Create dataset**
- Select **"From datastore"** and choose the configured datastore
- Browse and select the CSV files in `/raw/`

## Step 5: Pipeline Development in Designer

- Open **Azure ML Designer** and create a new pipeline
- Drag and drop the created dataset onto the canvas

## Step 6: Data Cleaning

- Add the **Summarize Data** module to view descriptive statistics
- Add the **Clean Missing Data** module:
  - Choose a strategy: remove rows, replace with mean/median, or interpolation (recommended for time series)
- Add the **Remove Duplicate Rows** module:
  - Select the key columns used to identify duplicates
- Add **Edit Metadata** to fix data types (convert the date column to DateTime)

## Step 7: Feature Engineering

- Add the **Execute Python Script** module
- Write a script to create the time-based features: `Hour`, `DayOfWeek`, `Month`, `Quarter`, `Year`, `DayOfYear`

## Step 8: Training Preparation

- Add **Select Columns in Dataset** to keep only the relevant columns
- Add **Split Data**: for forecasting, use a **temporal split** (not random), 80% train / 20% test

## Step 9: Model Training

- Choose an algorithm suited to forecasting
- Add the **Train Model** module to train the model
- Add **Score Model** to apply the trained model and generate predictions on the test data

## Step 10: Model Evaluation

- Add **Evaluate Model** to compute performance metrics

## Step 12: Model Registration

- Right-click the **Train Model** module → **Register model**
- Fill in the model name (e.g., `forecastingmodelv1`)

## Step 14: Inference Pipeline Creation

- Convert the training pipeline into an inference pipeline: click **Create inference pipeline → Real-time inference pipeline**
- The Designer automatically generates a simplified pipeline:
  - Removes the training modules
  - Keeps: **Import → Feature Engineering → Score Model**

---

## Data Governance

Implement data governance policies to ensure data quality, security, and integrity. Develop and maintain a detailed **data catalog** for better traceability and understanding of data sources.

## Required Resource Configuration

| Setting | Value |
|---|---|
| **Region** | North Europe |
| **Compute Cluster** | Azure Machine Learning |
| **Type** | CPU |
| **VM** | Standard_DS11_v2 (2 vCPU, 14 GB RAM) |
| **Min nodes** | 0 |
| **Max nodes** | 1 |
| **Autoscale** | Enabled |

## Assessment methods
Audit data ingestion and quality
Validate the architecture and reproducibility of the ML pipeline
Check Azure resource configuration

## Performance criteria
Accuracy and Reliability
Compliance and Safety
Documentation and Source Code