# The Full Stack Data Engineer

## Project Overview

This repository contains all the code and documentation for the book, "The Full Stack Data Engineer: Building a Modern Data Platform from Scratch on Google Cloud."

This book is for any software developer with a basic understanding of Python, SQL, and basic software development practices. By the end of this book you should feel confident setting up the entire data engineering technology infrastructure for a small to medium sized company.

The book is structured such that the skills learned in earlier chapters are built upon in later chapters. We'll be helping SalesCo, a fictional eCommerce company graduate from spreadsheets and direct database queries to a sophisticated modern data stack.

This repository contains both the contents of the book, and all of the supporting code. While the book describes why and how to use the code, all the code included in this repo is fully functional and comprises everything you need to set up and run a data platform on GCP.

While Google Cloud Platform (GCP) is being used in this book for the examples, the comparable alternatives on the other major cloud providers (AWS and Azure) will also be mentioned, though not explored in detail.


## Target Audience & Purpose

This repository is built to support readers of this book: Clone this repo to follow along with every chapter, execute the code examples, and build the entire platform piece-by-piece in your own GCP account.


## Architecture at a Glance

The platform is designed around a **Medallion Architecture** (Bronze, Silver, Gold layers), uses both batch and streaming pipelines, and leverages Google Cloud's managed services.

The system ingests data from three primary sources: a **Relational Database** (Postgres), request responses from an **external API**, and request paloads from and **internal API**. It manages data quality using **dbt** and **Great Expectations**, and orchestrates everything with **Airflow**.

## Core Technology Stack

| Category         | Tools & Technologies                               | Purpose                                                                                                  |
| ---------------- | -------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Cloud**        | `Google Cloud Platform (GCP)`                      | Primary cloud provider for all services.                                                                 |
| **Infrastructure** | `Terraform`                                        | Infrastructure as Code (IaC) for provisioning GCS, BigQuery, Pub/Sub, and IAM.                           |
| **Local Dev**    | `Docker & Docker Compose`, `Makefiles`             | Establishing a reproducible, single-command local environment for all services (including local Postgres). |
| **Data Lake & Warehouse** | `Google Cloud Storage (GCS)`, `BigQuery`         | The centralized, highly-scalable storage and analytical engine.                                          |
| **Orchestration** | `Apache Airflow (via Cloud Composer)`              | Managing all dependencies and scheduling daily batch pipelines.                                          |
| **Modeling & Quality** | `dbt (data build tool)`, `Great Expectations (GX)` | Transformation logic and rigorous data quality validation.                                               |
| **Streaming**    | `Google Pub/Sub`, `Apache Spark (PySpark/Dataproc Serverless)` | Handling high-velocity, real-time data ingestion and processing.                                         |
| **Governance**   | `DataHub (Data Catalog)`                           | Providing searchable metadata, lineage, and ownership across the platform.                               |

## Repository Structure (Monorepo)

The repository follows a clean monorepo pattern to logically separate the different technology components, making the codebase navigable:

| Directory             | Content                                                              | Relevant Chapters |
| --------------------- | -------------------------------------------------------------------- | ----------------- |
| `book_content/`       | The source Markdown files for the book content (used by MkDocs).     | All               |
| `infrastructure/`     | All Terraform configuration files to provision the GCP environment.  | 2, 5, 10, 12      |
| `src/`                | Contains all application-level Python code (extractors, streaming processors). | 3, 4, 11, 14      |
| `dbt_project/`        | The dbt project, including models, tests, and Great Expectations checks. | 6, 7              |
| `airflow_dags/`       | All Airflow DAG definitions for orchestrating batch workloads.       | 8                 |
| `governance/`         | Deployment files and setup for the DataHub Data Catalog.             | 12                |
| `docker-compose.yaml` | Defines the local development environment (Postgres, Python, etc.).  | 1                 |
| `Makefile`            | Command center for running, testing, and deploying the platform.     | 1, 9              |

## Getting Started (Local Setup)

To begin building the platform locally, you only need to ensure you have Git, Docker, and Make installed.

### Prerequisites

-   Git
-   Docker & Docker Compose
-   Make

### Step 1: Clone the Repository

```bash
git clone https://github.com/Nunie123/the_full_stack_data_engineer_book.git
cd the_full_stack_data_engineer_book
```

