# Infrastructure Architecture

## Overview
The infrastructure layer provides the foundational resources required to operate the Thoughtbulls Data Platform.

Infrastructure is provisioned using Terraform.

## AWS Infrastructure
Key AWS components:

- S3 Buckets
- IAM Roles
- IAM Policies
- Terraform backend storage

Example Unity Catalog storage bucket:

s3://thoughtbulls-uc-root-ap-south-1

## Databricks Workspaces

The platform contains the following workspaces:

- thoughtbulls-dev-workspace
- thoughtbulls-qa-workspace
- thoughtbulls-prod-workspace

Each workspace is connected to a Unity Catalog metastore.

## Metastore Design

One Unity Catalog metastore per region.

Example:

Region: ap-south-1

## Storage Layout

Root storage:

s3://thoughtbulls-uc-root-ap-south-1

Environment paths:

/dev/sales
/qa/sales
/prod/sales