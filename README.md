# serverless-genomics-pipeline
A fully automated, serverless genomics analysis pipeline built on AWS using Step Functions, Batch, and Terraform.
# 🧬 Serverless Genomics Analysis Pipeline on AWS

A fully automated, cost-effective genomics data analysis pipeline built on AWS using serverless architecture.

## 🚀 Overview
This project automates the analysis of raw DNA sequencing data at scale using AWS Step Functions, Batch, Docker, and Terraform.

## 🧠 Architecture
- **AWS Step Functions** – Orchestrates the 3-step workflow.
- **AWS Batch** – Runs compute-intensive bioinformatics tasks.
- **Amazon ECR** – Hosts Docker images for reproducible environments.
- **Amazon S3** – Stores input/output data.
- **Terraform** – Defines the infrastructure as code.

![Architecture Diagram](diagrams/architecture.png)

## ⚙️ Pipeline Steps
1. **Data Ingestion** – Upload raw FASTQ files to S3.
2. **Processing** – AWS Batch runs Dockerized genomics tools.
3. **Post-Processing** – Results stored and summarized in S3.

## 🧰 Technologies Used
AWS (Step Functions, Batch, ECR, S3) | Terraform | Docker | Python

## 📦 Setup Instructions
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/serverless-genomics-pipeline.git
