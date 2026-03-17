# Unity Catalog Governance

## Overview

Unity Catalog provides centralized governance for the data platform.

It manages:

- Catalogs
- Schemas
- Tables
- Permissions
- Storage access

## Governance Hierarchy

Metastore
→ Catalog
→ Schema
→ Tables

## Catalog Strategy

Catalogs are organized by environment and domain.

Naming pattern:

<environment>_<domain>

Examples:

dev_sales
qa_sales
prod_sales

## Schema Strategy

Schemas follow Medallion Architecture:

- bronze
- silver
- gold

## External Locations

External locations control storage access.

Examples:

ext_sales_dev
ext_sales_qa
ext_sales_prod

## Storage Mapping

Example mapping:

s3://thoughtbulls-uc-root-ap-south-1/dev/sales