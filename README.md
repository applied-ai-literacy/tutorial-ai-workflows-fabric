# Reproducible AI Workflows with Fabric  

![Version: v1.0](https://img.shields.io/badge/version-v1.0-blue.svg)
![Status: Published](https://img.shields.io/badge/status-published-brightgreen.svg)

*Accessibility verified: screen-reader friendly, plain-language compliant*

Built as part of the [Applied AI Innovation and Research Enablement (AIRE) program](https://github.com/aire-program).

Modern AI research depends on reproducibility—being able to move seamlessly from raw data to trained models and visualized insights.  
This tutorial introduces how to integrate **Azure Machine Learning Studio** with **Microsoft Fabric** to build a transparent, reproducible workflow. You’ll learn to move data between the two, automate model training, and visualize results in Power BI.  
By the end, you’ll have a working prototype of a data→model→visualization pipeline and a clear understanding of how to document and share it responsibly.

## What You’ll Learn
- Set up a reproducible AI workflow using **Azure ML Studio** and **Microsoft Fabric**.  
- Follow data from ingestion to training and visualization.  
- Apply version control, documentation, and ethical design to ensure transparency.  
- Reflect on reproducibility and accountability in [`/deliverables/REFLECTION.md`](deliverables/REFLECTION.md).

## Tools You’ll Use
- **Microsoft Fabric** – for data ingestion, transformation, and analytics integration.  
- **Azure Machine Learning Studio** – for model training, testing, and deployment.  
- **Power BI (within Fabric)** – for visualizing outputs and sharing reproducible dashboards.  
- **Excel Copilot** – for early-stage data cleaning and metadata organization.  

## Prerequisites
- A work or school Microsoft account with access to **Fabric** and **Power BI**. You can use the [60-day free Fabric trial](https://learn.microsoft.com/en-us/fabric/fundamentals/fabric-trial).  
- An Azure subscription for **Azure ML Studio**. Training a model uses paid computing time.  
- **If you don’t see Copilot in Excel:** it depends on your Microsoft 365 license. You can paste your text or table into [Copilot Chat](https://copilot.cloud.microsoft) and use the same prompts.  
- A small structured dataset (for example, CSV data on survey results, research metrics, or text classifications).  
- Basic familiarity with supervised learning or model evaluation concepts.  

## Hands-On Build

### Step 1 – Prepare Data in Excel  
**What:** Open your dataset in **Excel Copilot** and prompt:  
> “Clean this dataset and standardize missing values for machine learning.”  
**Why:** Well-structured data reduces noise and improves model reliability.  
**Validate:** Each column has consistent types (numeric, categorical, or text) and no empty cells. Save the file as a CSV.

### Step 2 – Import Data into Fabric  
**What:** In Fabric, create a **Lakehouse** and upload your CSV to its **Files** folder. Open the menu next to the file and choose **Load to Tables**.  
**Why:** Fabric centralizes storage and provides traceable access for AI modeling.  
**Validate:** The dataset appears under *Tables* with all fields properly detected.

### Step 3 – Add the Same Data to Azure ML Studio  
**What:** In [Azure ML Studio](https://ml.azure.com), go to **Data → Create**. Choose the **Tabular** type and upload the same CSV from your computer.  
**Why:** Using the same file in both places keeps the workflow reproducible. Azure ML can also read files directly from Fabric, but that is [still in preview and needs code](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-datastore).  
**Validate:** The dataset is listed under **Data**, and its row count matches the table in Fabric.

### Step 4 – Create and Train a Model  
**What:** Use **Automated ML** to select a target column and generate a predictive or classification model.  
**Why:** Automated ML accelerates experimentation while maintaining transparent logs of parameters and results.  
**Validate:** The *Run Details* page shows completed training jobs and evaluation metrics (accuracy, F1, or RMSE).

### Step 5 – Register and Version the Model  
**What:** Save the trained model to the Azure ML registry, noting version and metadata.  
**Why:** Versioning ensures others can reproduce or audit your workflow later.  
**Validate:** The model appears under *Models → Registered Models* with a version tag.

### Step 6 – Bring Model Results into Fabric  
**What:** Save your model’s metrics, and any predictions you made, as CSV files. Upload them to your lakehouse, and choose **Load to Tables** for each one.  
**Why:** Keeping the results next to the original data completes the path from data to model to chart.  
**Validate:** The predictions and metrics appear as new tables in Fabric.

### Step 7 – Visualize in Power BI  
**What:** Create a new **Power BI** report within Fabric and connect it to your model output tables.  
**Why:** Visualization transforms quantitative model results into communicable insights.  
**Validate:** Charts and visuals accurately represent metrics and predictions.

### Step 8 – Document Workflow Steps  
**What:** Open your Fabric workspace, switch to **Lineage view**, and take a screenshot. Then write down the steps that happened in Azure ML: the dataset version, training job name, and model version.  
**Why:** Lineage view shows only what happened inside Fabric. Your notes cover the rest.  
**Validate:** Someone else could follow your notes from the original file to the final chart.

### Step 9 – Reflect on Reproducibility and Ethics  
**What:** In `/deliverables/REFLECTION.md`, summarize how AI workflows can remain ethical and verifiable.  
**Why:** Reflection reinforces responsible research practices and sustainable design.  
**Validate:** Reflection includes notes on dataset provenance, model bias, and version tracking.

## Responsible AI Checklist
| Principle | Workflow Question |
|------------|--------------------|
| **Bias** | Does the model exhibit systematic errors related to input categories? |
| **Consent** | Were datasets collected and shared under appropriate terms of use? |
| **Provenance** | Is the data lineage fully documented from source to output? |
| **Accessibility** | Are workflow assets available in accessible formats for all collaborators? |
| **Contextual Risk** | Could model predictions be misinterpreted or misused without context? |

## Validate & Troubleshoot
- **No “Load to Tables” option?** Check that the file is a CSV or Parquet file, not Excel.  
- **Model training failed?** Ensure all columns are clean and numeric fields have no nulls.  
- **Power BI missing data?** Refresh dataset permissions under *Model → Manage Connections*.  
- **Version confusion?** Check model version history in Azure ML registry and log changes.  

## Deliverable Checklist
- [ ] Dataset cleaned and uploaded to Fabric.  
- [ ] Model trained and versioned in Azure ML Studio.  
- [ ] Results visualized in Power BI.  
- [ ] Workflow documented and reflected in `/deliverables/REFLECTION.md`.  

© 2025 Ethan Watrall. Licensed under the MIT License.
