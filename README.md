# Reproducible AI Workflows with Fabric  

![Version: v1.0](https://img.shields.io/badge/version-v1.0-blue.svg)
![Status: Published](https://img.shields.io/badge/status-published-brightgreen.svg)

*Accessibility verified: screen-reader friendly, plain-language compliant*

Built as part of the [Applied AI Innovation and Research Enablement (AIRE) program](https://github.com/aire-program).

Modern AI research depends on reproducibility—being able to move seamlessly from raw data to trained models and visualized insights.  
This tutorial introduces how to integrate **Azure Machine Learning Studio** with **Microsoft Fabric** to build a transparent, reproducible workflow. You’ll learn to connect datasets, automate model training, and visualize results in Power BI—all within Microsoft’s education-tier tools.  
By the end, you’ll have a working prototype of a data→model→visualization pipeline and a clear understanding of how to document and share it responsibly.

## What You’ll Learn
- Set up a reproducible AI pipeline connecting **Azure ML Studio** and **Microsoft Fabric**.  
- Automate the flow of data from ingestion to training and visualization.  
- Apply version control, documentation, and ethical design to ensure transparency.  
- Reflect on reproducibility and accountability in [`/deliverables/REFLECTION.md`](deliverables/REFLECTION.md).

## Tools You’ll Use
- **Microsoft Fabric** – for data ingestion, transformation, and analytics integration.  
- **Azure Machine Learning Studio** – for model training, testing, and deployment.  
- **Power BI (within Fabric)** – for visualizing outputs and sharing reproducible dashboards.  
- **Excel Copilot** – for early-stage data cleaning and metadata organization.  

## Prerequisites
- A Microsoft account with access to **Fabric**, **Azure ML Studio**, and **Power BI (education or free tier)**.  
- A small structured dataset (for example, CSV data on survey results, research metrics, or text classifications).  
- Basic familiarity with supervised learning or model evaluation concepts.  

## Hands-On Build

### Step 1 – Prepare Data in Excel  
**What:** Open your dataset in **Excel Copilot** and prompt:  
> “Clean this dataset and standardize missing values for machine learning.”  
**Why:** Well-structured data reduces noise and improves model reliability.  
**Validate:** Each column has consistent types (numeric, categorical, or text) and no empty cells.

### Step 2 – Import Data into Fabric  
**What:** Upload the cleaned dataset into **Fabric Data Lakehouse** and confirm its schema.  
**Why:** Fabric centralizes storage and provides traceable access for AI modeling.  
**Validate:** The dataset appears under *Tables* with all fields properly detected.

### Step 3 – Connect Fabric to Azure ML Studio  
**What:** In **Azure ML Studio**, choose **Data → Connectors → Fabric Data Lakehouse** and select your dataset.  
**Why:** This establishes a secure data pipeline between Fabric and ML Studio for reproducibility.  
**Validate:** The dataset is visible in Azure ML Studio’s *Data Assets* panel.

### Step 4 – Create and Train a Model  
**What:** Use **Automated ML** to select a target column and generate a predictive or classification model.  
**Why:** Automated ML accelerates experimentation while maintaining transparent logs of parameters and results.  
**Validate:** The *Run Details* page shows completed training jobs and evaluation metrics (accuracy, F1, or RMSE).

### Step 5 – Register and Version the Model  
**What:** Save the trained model to the Azure ML registry, noting version and metadata.  
**Why:** Versioning ensures others can reproduce or audit your workflow later.  
**Validate:** The model appears under *Models → Registered Models* with a version tag.

### Step 6 – Export Model Results to Fabric  
**What:** Return to **Fabric** and link to the Azure ML output dataset using *OneLake Integration*.  
**Why:** Exporting results closes the data loop between model training and analytics.  
**Validate:** You can view prediction outputs and model summaries as new tables in Fabric.

### Step 7 – Visualize in Power BI  
**What:** Create a new **Power BI** report within Fabric and connect it to your model output tables.  
**Why:** Visualization transforms quantitative model results into communicable insights.  
**Validate:** Charts and visuals accurately represent metrics and predictions.

### Step 8 – Document Workflow Steps  
**What:** Use Fabric’s **Data Lineage View** to export a visual summary of your data→model→visualization pipeline.  
**Why:** Documenting each step ensures transparency and supports academic reproducibility.  
**Validate:** The lineage view shows every connected process from ingestion to output.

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
- **Data connection error?** Re-authenticate Fabric access credentials in Azure ML Studio.  
- **Model training failed?** Ensure all columns are clean and numeric fields have no nulls.  
- **Power BI missing data?** Refresh dataset permissions under *Model → Manage Connections*.  
- **Version confusion?** Check model version history in Azure ML registry and log changes.  

## Deliverable Checklist
- [ ] Dataset cleaned and uploaded to Fabric.  
- [ ] Model trained and versioned in Azure ML Studio.  
- [ ] Results visualized in Power BI.  
- [ ] Workflow documented and reflected in `/deliverables/REFLECTION.md`.  

© 2025 Ethan Watrall. Licensed under the MIT License.
