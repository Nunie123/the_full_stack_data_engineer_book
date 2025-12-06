
# The Full Stack Data Engineer

## Building a Modern Data Platform from Scratch on Google Cloud

Data is one of the most valuable assets of many organizations. Unfortunately, it is also often mismanaged.

When data is handled well a company can effectively manage their operations, understand their customers, improve their products, and thrive in their industry. When it's managed poorly organizations become lost, unable to understand what they're doing now and therefore incapable of making effective decisions about their future.

This book is intended to give anyone with basic software development experience the tools and understanding to build and entire data platform from scratch. Fundamentally, data engineering is about moving, changing, and storing data. This book covers some of the most common patterns for small to mid-size companies as they deal with moving, changing, and storing data, though it is far from comprehensive.

This book is called The Full Stack Data Engineer because it reflects the experience of many data engineers at smaller companies, where in order to be successful they must have proficiency across an array of areas, such as database administration, application development, data modeling, machine learning, DevOps, data analytics, system design, data governance, and data visualization, among others. While there are certainly specialists in our field (someone who specializes on Spark query tuning, for example), generalists are often the norm in smaller organizations. This book is intended to highlight the skills and common tools that are important for a data engineer to know, and give an introduction into each of those areas.

## How To Read This Book

This book is intended to be read in order, as the skills and tools discussed in each chapter will be built upon in the following chapters. There will be snippets of code embedded directly within the chapters for illustrative purposes, but there will also be references to code elsewhere in this code repository.

The code in this repository has all been deployed and tested. You are encouraged to clone this book's repository to your computer and execute the code along with the book. By the end of the book you will have a fully functional data plaform running in the cloud.

Be aware that Google charges for the use of their cloud services. I conclude every chapter with a "Teardown" section that explains how to remove any services you have built from GCP. However, you will likely still incur some cloud charges, as some services we will be using, like Composer, can be quite expensive. I will discuss estimated costs at the start of each chapter, but I advise you to use caution and perform your own research about what costs you might incur for using particular GCP services.

## Your Role As The First Data Engineer at SalesCo

This book proceeds through the scenario that you have been hired by SalesCo, an up-and-coming e-commerce company that has hired you as their first data engineer. During your interview you've learned that the company has four main intiatives right now:

1. They want to reduce the amount of time it takes to generate sales performance figures.
2. They want to reduce the amount of time it takes to ship items to their customers.
3. They want to email coupons to customers that they don't think will be returning to the site.
4. They want to know why customers are adding items to their basket but not checking out.

The problems they are facing are:

1. Much of the data they would like to use is on their vendors' sites (e.g. the company that processes their credit card purchases) and is currently being downloaded manually.
2. Their analytics team is complaining that their database is too slow, and their IT operations team is complaining that analytical queries are impacting site performance.
3. Their analytics and data science teams can't find the data they need.
4. Different teams are producing reports with conflicting numbers and leadership doesn't know what's accurate.
5. They don't know how to handle the high volume of data they won't to use to better understand their customers.
6. Much of their analytics is being done through manually gathered reports that are then compiled into spreadsheets.

In each chapter we will work towards enabling SalesCo to complete their initiative and address their problems.

## Part I: The Foundation (Local Development & Infrastructure)

### Chapter 1: The Setup - Containers & Scripting

**Goal:** Establish a reproducible development environment.

**Tools:** Python, Docker, Docker Compose, Makefiles, Git.

**Description:**

- The "It Works on My Machine" Problem: Moving to containerized development.
- Docker & Docker Compose: Setting up docker-compose.yaml to spin up a local development stack (including a local Postgres instance to act as our mock "source" database).
- The Makefile: Creating a Makefile to abstract complex commands (e.g., make up, make test, make deploy) so we don't have to remember long CLI strings.
- **Outcome:** A local environment running entirely in Docker, controlled via simple Make commands.

### Chapter 2: Infrastructure as Code (IaC) - The Basics

**Goal:** Provision the initial cloud resources without clicking in the console.

**Tools:** Terraform, GCP IAM, Google Cloud Storage (GCS).

**Description:**

- Why we never click buttons in the cloud console.
- Setting up a GCP Project and Service Accounts securely.
- Writing Terraform modules to create GCS buckets (our Data Lake).
- **Outcome:** A GCS bucket created via Terraform commands.

## Part II: The Batch Pipeline (The Bronze & Silver Layers)

### Chapter 3: Ingestion I - The API Source

**Goal:** Extract data from a mock external Web API and land it in the lake.

**Tools:** Python, Cloud Functions, GCS, Web APIs.

**Description:**

- Writing a robust Python extractor (handling retries, pagination, and API rate limits).
- Deploying this script as a Google Cloud Function (GCF) for serverless execution.
- Landing raw JSON data into the "Bronze" layer of GCS.
- **Outcome:** Raw daily JSON files appearing in GCS automatically.

### Chapter 4: Ingestion II - The Relational Database

**Goal:** Ingesting transactional data from a SQL database (Postgres) into the Data Lake.

**Tools:** Cloud SQL (Postgres), Python (SQLAlchemy/Pandas), GCS.

**Description:**

- Setting up a Cloud SQL Postgres instance (representing the company's "Production App DB").
- Strategies for extraction: Full snapshots vs. Incremental loading (Watermarking).
- Writing a Python extraction pipeline to dump table data to Parquet format and upload to GCS.
- **Outcome:** Transactional customer and order data landing in GCS alongside our API data.

### Chapter 6: Transformation - dbt

**Goal:** Cleaning and modeling the data (The Silver Layer).

**Tools:** dbt (Core), BigQuery, SQL.

**Description:**

- Setting up a dbt project structure.
- The "Medallion Architecture" explained: Bronze (Raw) → Silver (Cleaned) → Gold (Aggregated).
- Writing dbt models to join the API data with the Relational Database data.
- **Outcome:** Clean dim_products, dim_customers, and fct_orders tables in the Silver dataset.

### Chapter 7: Data Quality - Trusting Your Data

**Goal:** Stopping bad data before it ruins the dashboard.

**Tools:** Great Expectations (GX), dbt tests.

**Description:**

- The difference between schema tests (dbt) and data validation (GX).
- Implementing "Circuit Breakers": Stopping the pipeline if data quality fails.
- Writing a custom expectation suite for our API and Database data.
- **Outcome:** A pipeline that fails loudly and descriptively when data is bad.

## Part III: Orchestration & Automation

### Chapter 8: The Orchestrator - Airflow

**Goal:** Managing dependencies and scheduling.

**Tools:** Cloud Composer (Managed Airflow) or Airflow on Compute Engine.

**Description:**

- Why cron jobs aren't enough.
- Core Airflow concepts: DAGs, Operators, Sensors.
- Building a Master DAG: Triggers Cloud Function → Extracts from Cloud SQL → Loads to BQ → Runs dbt models → Checks Quality.
- **Outcome:** A fully visualized green DAG that runs the entire platform daily.

### Chapter 9: CI/CD - Deployment Pipelines

**Goal:** Automating the deployment of code and infrastructure.

**Tools:** GitHub Actions, Makefiles.

**Description:**

- Setting up a CI/CD pipeline.
- On Pull Request: Run make test, lint Python code, terraform plan.
- On Merge: terraform apply, deploy Cloud Functions, update Airflow DAGs.
- **Outcome:** You push code to GitHub, and the production infrastructure updates itself.

## Part IV: High Velocity & Scale (Streaming & Real-Time)

### Chapter 10: Event-Driven Architecture

**Goal:** Handling high-volume real-time data events (e.g., user clicks or IoT sensor data).

**Tools:** Google Pub/Sub, Python Publishers.

**Description:**

- Moving from batch to streaming mentalities.
- Setting up a Pub/Sub topic and subscription via Terraform.
- Writing a dummy Python script to generate high-velocity "events" and push them to Pub/Sub.
- **Outcome:** A live stream of messages flowing into the cloud.

### Chapter 11: Stream Processing with Spark

**Goal:** Processing the firehose of data in real-time.

**Tools:** Apache Spark (Dataproc Serverless or on GKE), Python (PySpark).

**Description:**

- Introduction to Spark Structured Streaming.
- Reading from Pub/Sub, performing windowed aggregations (e.g., "sales per minute").
- Writing the stream output to BigQuery (Storage Write API) and GCS.
- **Outcome:** A real-time dashboard table in BigQuery updating every few seconds.

### Chapter 12: Real-Time Ingestion - The API Endpoint

**Goal:** Building a low-latency, secure HTTP endpoint to ingest micro-events directly to BigQuery.

**Tools:** FastAPI, Cloud Run, BigQuery (Streaming Insert).

**Description:**

- When to choose a REST API over a message broker (Pub/Sub).
- Designing the API: Pydantic schemas for input validation and data contracts.
- Writing a FastAPI endpoint to receive JSON data and immediately stream it to a BigQuery table using the Storage Write API or client.insert_rows_json.
- Deploying the FastAPI app as a containerized service on Cloud Run for scalability.
- **Outcome:** A secure, high-availability HTTP endpoint capable of instantly capturing user feedback or small transactions directly into the raw data layer.

### Chapter 13: LLM Pipelines - Data Augmentation

**Goal:** Using the data platform to feed AI, and using AI to enrich data.

**Tools:** BigQuery ML (or Vertex AI), Gemini (via API).

**Description:**

- Task 1 (AI for Data): Using an LLM to clean messy user-entered text fields in our Silver layer.
- Task 2 (Data for AI): Building a vector embedding pipeline for a RAG (Retrieval-Augmented Generation) system using our Gold data.
- **Outcome:** A table enriched with sentiment analysis scores generated by an LLM.

## Part V: The Modern Enterprise (Analtics, Monitoring, and Governance)

### Chapter 14: Analytics & Visualizations

**Goal:** Proving value to the business and serving data back into applications.

**Tools:** Looker Studio (formerly Data Studio) or Streamlit, FastAPI.

**Description:**

- Connecting the Gold layer to a dashboard.
- Building a simple API (using Python FastAPI on Cloud Run) to serve data back to the product application (Reverse ETL concept).
- **Outcome:** A live dashboard and a working API endpoint for product consumption.

### Chapter 15: Monitoring & Alerting

**Goal:** Keeping the platform running and cheap.

**Tools:** Cloud Monitoring, Budget Alerts.

**Description:**

- Setting up alerts for pipeline failures (Slack integration).
- Analyzing BigQuery costs and optimizing queries.
- **Outcome:** A dashboard showing the health and cost of the platform.

### Chapter 16: Data Governance

**Goal:** Structuring the platform for scale and discoverability.

**Tools:** DataHub (Data Catalog), BigQuery IAM, Terraform.

**Description:**

- Data Governance: Why we need it (compliance, discovery, ownership).
- The Data Catalog: Deploying DataHub (using Docker/K8s) to automatically crawl BigQuery and Airflow.
- Lineage: Visualizing the flow of data from the Postgres Source → Airflow → BigQuery → dbt → Dashboard.
- Data Mesh Principles: Breaking the monolith into "Domains".
- **Outcome:** A searchable Data Catalog where users can see who owns what data and where it comes from.
