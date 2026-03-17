# Security Model

## Overview

The platform implements security controls to protect infrastructure and data assets.

## Identity Management

Authentication mechanisms include:

- Databricks Service Principals
- IAM Roles
- Workspace Users

## Access Control

Unity Catalog manages fine-grained permissions.

Examples:

SELECT
MODIFY
USE SCHEMA
USE CATALOG

## Secrets Management

Sensitive credentials are stored using Databricks Secrets.

## Data Protection

Security controls include:

- Encryption at rest
- Controlled storage access
- Access auditing