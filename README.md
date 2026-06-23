# 🚀 NASA APOD ETL Pipeline

### Automating Daily Space Media Ingestion with Apache Airflow, PostgreSQL, Astronomer & Docker

> **What happens when a business or platform depends on external data that changes every day — but there’s no reliable system to collect, structure, and store it automatically?**
> Data gets missed. Teams waste time on repetitive API calls. Historical records become inconsistent. Analytics becomes unreliable. And the whole workflow depends on manual effort that doesn’t scale.

This project solves that problem by building a **scheduled ETL pipeline** that automatically fetches NASA’s **Astronomy Picture of the Day (APOD)** data every day, transforms the useful metadata, and stores it in **PostgreSQL** for downstream use in dashboards, analytics, archives, or applications.

Built using **Apache Airflow**, **Astronomer**, **Docker**, and **PostgreSQL**, this project demonstrates how recurring external data ingestion can be turned into a **reliable, repeatable, production-style pipeline**.

---

# 🌍 The Problem

Organizations often rely on **external APIs** for continuously changing data:

* news platforms pulling daily headlines
* fintech products fetching market data
* media platforms ingesting content metadata
* internal teams collecting public datasets for dashboards or reporting
* ML/data teams maintaining a growing historical dataset from a third-party source

The challenge is not fetching data **once**.
The challenge is building a system that can fetch it **every day, reliably, without manual effort**, and store it in a structured way for future use.

Without a proper pipeline, teams usually face problems like:

## ❌ Common Pain Points

### 1. Manual API Collection Doesn’t Scale

Someone has to remember to call the API, save the response, and insert it into a database. This quickly becomes repetitive and error-prone.

### 2. Historical Data Gets Lost

If data is fetched only when needed, there’s no proper historical archive. Teams lose the ability to analyze trends over time.

### 3. Inconsistent Data Storage

Raw API responses are often stored inconsistently or not stored at all, making downstream usage difficult.

### 4. No Reliable Scheduling or Monitoring

Without orchestration, the process depends on scripts being run manually or ad-hoc cron jobs with little visibility.

### 5. Downstream Systems Suffer

Dashboards, analytics workflows, or applications depending on fresh daily data become unreliable if ingestion is not automated.

---

# 💡 The Solution

This project builds an **automated daily ETL pipeline** for NASA’s APOD API.

Every day, the pipeline:

1. **Checks/creates the destination table**
2. **Calls NASA’s APOD API**
3. **Extracts the relevant metadata**
4. **Transforms the raw response into a clean structured record**
5. **Loads the data into PostgreSQL**
6. **Makes the data available for future analysis, dashboards, or apps**

Instead of relying on manual API calls, the pipeline turns APOD ingestion into a **scheduled data product**.

---

# 🎯 Why This Matters

Although this project uses NASA’s APOD API, the pattern is much bigger than the dataset itself.

This is the same kind of problem companies solve when they need to:

* ingest external data daily
* maintain a historical data archive
* automate recurring backend workflows
* build reliable pipelines instead of one-off scripts
* make data available to BI tools, dashboards, or ML systems

So the value of this project is not “I fetched NASA data.”
The value is:

> **I built a repeatable pipeline that transforms an external daily-changing API into a reliable structured data asset.**

That is the real engineering story.

---

# 🏗️ Solution Overview

The system is built as an **ETL pipeline orchestrated with Apache Airflow**.

* **Extract** → Fetch daily APOD data from NASA API
* **Transform** → Keep only the fields needed for storage and downstream use
* **Load** → Insert the transformed data into PostgreSQL
* **Schedule** → Run the workflow automatically every day using Airflow

---

# 🔄 Pipeline Architecture

```mermaid
flowchart LR
    A[NASA APOD API] --> B[Airflow Extract Task]
    B --> C[Transform APOD Metadata]
    C --> D[PostgreSQL Storage]
    D --> E[Historical Dataset / Analytics / Dashboard / App Consumption]
```

---

# ⚙️ Workflow Orchestration

```mermaid
flowchart TD
    A[Start Daily DAG Run] --> B[Create Table if Not Exists]
    B --> C[Call NASA APOD API]
    C --> D[Extract Relevant Fields]
    D --> E[Load into PostgreSQL]
    E --> F[Store Daily Historical Record]
```

---

# 🧠 DAG Task Flow

```mermaid
graph LR
    create_table[Create PostgreSQL Table] --> extract_apod[Extract APOD from NASA API]
    extract_apod --> transform_data[Transform Response]
    transform_data --> load_postgres[Load Data into PostgreSQL]
```

---

# ✨ What This Pipeline Delivers

## 1. Automated Daily Data Ingestion

The system runs on a **daily schedule**, removing the need for manual API calls.

## 2. Structured Historical Storage

Instead of fetching only the latest record on demand, the pipeline stores APOD data over time in a relational database.

## 3. Repeatable and Reliable Workflow

Airflow turns the process into a **managed workflow** rather than a standalone script.

## 4. Better Readiness for Analytics and Applications

Once the data is stored in PostgreSQL, it can be used for:

* dashboards
* reporting
* personal archive applications
* data exploration
* downstream ML or metadata enrichment workflows

## 5. Production-Style Thinking

The project demonstrates how to think beyond “run a Python script” and instead design a workflow around:

* scheduling
* orchestration
* storage
* maintainability
* future extensibility

---

# 📦 What Data Is Stored?

From the APOD API response, the pipeline stores the most useful fields for downstream consumption:

* **title** → title of the astronomy media
* **explanation** → textual description of the APOD entry
* **url** → image/video URL
* **date** → APOD publication date
* **media_type** → whether the content is an image or video

This creates a clean, queryable dataset rather than storing the raw API response as-is.

---

# 🛠️ Tech Stack

| Layer                     | Technology     |
| ------------------------- | -------------- |
| Orchestration             | Apache Airflow |
| Local Airflow Environment | Astronomer     |
| Containerization          | Docker         |
| Data Source               | NASA APOD API  |
| Storage                   | PostgreSQL     |
| Language                  | Python         |

---

# 📂 Project Structure

```bash
NASA-APOD-ETL/
│
├── dags/
│   └── nasa_apod_postgres.py
│
├── Dockerfile
├── requirements.txt
├── README.md
└── airflow / astronomer project files
```

---

# 🚀 How the Pipeline Works

## Step 1 — Prepare the Destination Table

Before loading data, the pipeline ensures the target PostgreSQL table exists.
This makes the workflow safe to run repeatedly without manual DB setup each time.

## Step 2 — Fetch the Latest APOD Record

A scheduled task calls the NASA APOD API and retrieves the current day’s astronomy media metadata.

## Step 3 — Transform the Raw Response

The API response contains multiple fields, but only the most relevant fields are selected and structured for storage.

## Step 4 — Load into PostgreSQL

The transformed data is inserted into PostgreSQL, where it becomes part of a growing historical dataset.

---

# 📈 Business / Engineering Impact

Even though this is a learning project, the design reflects a real business need:

## Before

* API data must be fetched manually
* no proper historical record
* downstream tools depend on ad-hoc scripts
* high chance of missed or inconsistent data ingestion

## After

* data ingestion is scheduled and automated
* daily records are stored in a central database
* historical analysis becomes possible
* the workflow is easier to maintain and extend
* the system behaves more like a production pipeline than a one-time script

---

# 🔍 Example Use Cases of the Stored Data

Once APOD data is available in PostgreSQL, it can support things like:

* **Astronomy archive dashboard** showing APOD history over time
* **content browsing app** for past APOD entries
* **metadata analytics** on media type, publication frequency, or content trends
* **LLM / search application** over APOD explanations and titles
* **image or media enrichment pipeline** that extends the metadata further

---

# 🧪 Why Apache Airflow Here?

This project could have been written as a simple Python script plus cron.
But using **Airflow** makes the solution much more aligned with real data engineering workflows.

Airflow provides:

* clear task separation (**extract → transform → load**)
* scheduling and orchestration
* easier debugging and monitoring
* better extensibility as the workflow grows
* a more production-oriented pipeline design

In other words, the goal was not just to automate a task —
it was to automate it in a way that resembles how recurring data pipelines are managed in real systems.

---

# 🐳 Why Docker + Astronomer?

Running Airflow locally can be messy because of dependencies and services.
Using **Docker** and **Astronomer** makes the development environment reproducible and easier to manage.

This gives:

* isolated environment setup
* smoother Airflow local development
* consistency across runs
* a cleaner workflow for testing DAGs and services

---

# ⚠️ Current Scope

This version focuses on the **core ETL flow**:

* scheduled extraction
* transformation of the API response
* loading into PostgreSQL

It is intentionally kept simple to demonstrate the pipeline architecture clearly.

---

# 🔭 Future Improvements

To make the project more production-grade, the next steps would be:

## 1. Prevent Duplicate Records

If the DAG runs again for the same date, duplicate rows may be inserted.
A better version would enforce uniqueness on the APOD date.

## 2. Add Data Quality Checks

Validate missing fields, malformed dates, and unexpected media types before loading.

## 3. Add Retry / Failure Handling

Improve reliability with retries, alerts, and failure monitoring.

## 4. Store More APOD Metadata

The pipeline can be extended to include fields like:

* HD image URL
* copyright
* thumbnail URL
* service version

## 5. Build a Dashboard on Top

A frontend or BI dashboard can turn the stored APOD history into a browsable data product.

## 6. Add Backfill Support

Instead of only collecting the latest record, the pipeline can fetch APOD entries for an entire historical date range.

---

# 🏁 Key Takeaway

This project is not just about NASA’s Astronomy Picture of the Day.

It is about solving a **common engineering problem**:

> **How do we convert an external API that changes every day into a reliable, automated, structured, and reusable data asset?**

By building this ETL pipeline with **Airflow, PostgreSQL, Astronomer, and Docker**, the project demonstrates a practical pattern for:

* scheduled ingestion
* data orchestration
* historical storage
* backend automation
* and production-style data workflow design

---

# 👨‍💻 Author

**Priyam Jain**
Computer Science Student | Interested in backend systems, data workflows, ML systems, and building impactful technology
