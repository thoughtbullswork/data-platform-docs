# Thoughtbulls Data Platform – Platform Overview

## Introduction
The Thoughtbulls Data Platform provides a scalable and governed environment for data ingestion,
processing, analytics, and machine learning.

The platform architecture is based on:
- Databricks Lakehouse Platform
- Unity Catalog for governance
- Terraform for infrastructure automation
- AWS cloud infrastructure
- Delta Lake storage format

## Platform Objectives
- Centralized and governed data platform
- Scalable data ingestion and processing
- Standardized data architecture
- Enable analytics, BI, and machine learning workloads

## Technology Stack

| Layer | Technology |
|------|------------|
| Cloud | AWS |
| Data Platform | Databricks |
| Governance | Unity Catalog |
| Infrastructure as Code | Terraform |
| Storage Format | Delta Lake |
| Orchestration | Databricks Workflows |

## Platform Layers

1. Infrastructure Layer
2. Governance Layer
3. Data Processing Layer
4. Data Consumption Layer

## Environments
The platform supports the following environments:

- dev
- qa
- prod

Each environment is logically isolated.