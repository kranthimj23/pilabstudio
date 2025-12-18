# PiLab Studio - CI/CD Automation Toolkit

## Overview

This repository is a CI/CD automation toolkit designed to manage multi-environment deployments on Google Cloud Platform (GKE). It automates the promotion of application configurations, database scripts, and infrastructure definitions across environments using a "promotion repository" pattern.

## Repository Structure

```
pilabstudio/
├── groovy/                          # Jenkins pipeline definitions
│   ├── create-release-note          # Pipeline for creating release notes
│   └── generate-config              # Pipeline for generating configurations
├── backend/                         # Python automation scripts
│   ├── app/                         # Application deployment scripts
│   │   ├── ci/                      # Continuous Integration
│   │   │   └── scripts/
│   │   │       └── deploy_to_gke.py # Deploy to GKE using Helm
│   │   └── cd/                      # Continuous Deployment
│   │       └── scripts/
│   │           ├── merger.py                    # Branch/environment management
│   │           ├── create-release-note.py       # Release note generation
│   │           ├── generate-config.py           # Configuration generation
│   │           ├── values-promotion.py          # Values aggregation
│   │           ├── app_db_infra_pull_services.py # Service file collection
│   │           ├── deploy.py                    # Helm deployment
│   │           └── database_scripts_merger.py   # DB script merging
│   ├── db/                          # Database deployment scripts
│   │   ├── ci/scripts/
│   │   │   └── sparse.py            # Sparse checkout for DB scripts (CI)
│   │   └── cd/scripts/
│   │       └── sparse_cd.py         # Sparse checkout for DB scripts (CD)
│   └── infra/                       # Infrastructure scripts
│       └── cd/scripts/
│           ├── generate_tfvars.py   # Generate Terraform tfvars from Excel
│           ├── drift_lower_env.py   # Detect infrastructure drift
│           └── drift_promotion.py   # Apply drift changes
└── README.md
```

## Key Components

### 1. Branch & Environment Management (`merger.py`)

This script manages the promotion workflow across environments by:

- Reading an Excel "meta-sheet" that tracks which release branches are deployed to which environments
- Automatically creating new release branches (e.g., `release/1.0.0`) when promoting from dev
- Updating the meta-sheet with new branch information
- Supporting environment chains like: dev -> sit -> uat -> prod

The meta-sheet uses 'X' markers to indicate environments where a branch hasn't been deployed yet.

### 2. Release Note Generation (`create-release-note.py`)

Generates comprehensive release notes by:

- Comparing YAML configuration files between two branches/environments
- Identifying added, modified, and deleted services
- Extracting build numbers from Docker image tags
- Creating Excel-based release notes with a Summary sheet
- Tracking changes at the field level within each service configuration

### 3. Configuration Generation (`generate-config.py`)

Applies changes from release notes to configuration files:

- Reads the release notes from Excel spreadsheets
- Applies changes to YAML configuration files for Helm charts
- Handles special cases for 'data' and 'env' service types
- Updates deployment templates with new service configurations
- Supports add, modify, and delete operations

### 4. Values Aggregation (`values-promotion.py`, `app_db_infra_pull_services.py`)

Consolidates configuration files from multiple repositories:

- Pulls YAML files from multiple service repositories
- Collects AQL (Aerospike Query Language) scripts
- Collects SQL scripts
- Gathers infrastructure configuration files
- Pushes consolidated files to a central "promotion repository"

### 5. Deployment Scripts (`deploy.py`, `deploy_to_gke.py`)

Handles actual deployments to GKE:

- `deploy.py`: Reads service lists from text files and deploys using Helm
- `deploy_to_gke.py`: Updates Helm chart values with new image tags and deploys to GKE clusters
- Supports namespace-based deployments
- Commits updated YAML files back to the repository

### 6. Database Scripts Management (`sparse.py`, `sparse_cd.py`, `database_scripts_merger.py`)

Manages database migration scripts:

- Uses git sparse checkout to fetch only database scripts (efficient for large repos)
- Supports both AQL (Aerospike) and SQL scripts
- Merges scripts from multiple branches in order
- Creates execution order files (e.g., `dev.txt`, `sit.txt`)
- Replaces environment-specific values when promoting

### 7. Infrastructure Management (`generate_tfvars.py`, `drift_lower_env.py`, `drift_promotion.py`)

Manages Terraform infrastructure:

- `generate_tfvars.py`: Generates `.tfvars` files from Excel spreadsheets using templates
  - Supports: GKE clusters, node pools, buckets, Pub/Sub subscriptions, BigQuery, metric alert policies
- `drift_lower_env.py`: Detects infrastructure drift between environments by comparing Excel sheets
- `drift_promotion.py`: Applies drift changes to target environment configurations

## Jenkins Integration

The Groovy pipelines in `/groovy` orchestrate the Python scripts:

### create-release-note Pipeline

1. Checks out the promotion repository
2. Runs `merger.py` to determine branches and create new ones if needed
3. Runs `values-promotion.py` to sync files (if new branch created)
4. Runs `create-release-note.py` to generate release notes

### generate-config Pipeline

1. Checks out the promotion branch
2. Checks for recent commits updating release notes
3. Runs `generate-config.py` to apply changes if release notes were updated

## Data Flow

```
Service Repos (dev branches)
         │
         ▼
   values-promotion.py
         │
         ▼
  Promotion Repository
    (release branches)
         │
         ▼
   create-release-note.py
         │
         ▼
  Release Notes (Excel)
         │
         ▼
   generate-config.py
         │
         ▼
  Updated Configs (YAML)
         │
         ▼
     deploy.py
         │
         ▼
   GKE Deployment
```

## Key Dependencies

- Python 3.11
- openpyxl (Excel file handling)
- PyYAML (YAML parsing)
- pandas (data manipulation for infrastructure scripts)
- hcl2 (Terraform syntax validation)
- Git (version control operations)
- Helm (Kubernetes deployments)
- gcloud CLI (GKE authentication)

## Environment Variables

The scripts rely on several environment variables:

- `GIT_TOKEN`: GitHub authentication token
- `app-repo-list`: List of application repositories
- `aql-db-repo-list`: List of AQL database repositories
- `sql-db-repo-list`: List of SQL database repositories
- `infra-repo-list`: List of infrastructure repositories
- `PYTHON_EXEC`: Python executable path (default: python3.11)

## Important Notes

1. **Not Standalone**: This toolkit is designed to run within Jenkins with configured credentials and environment variables. It cannot be run independently without proper setup.

2. **Excel as Source of Truth**: The system uses Excel files extensively for:
   - Tracking deployment state (meta-sheet.xlsx)
   - Release notes and change tracking
   - Infrastructure configuration (infra_sheet.xlsx)

3. **Git as Promotion Mechanism**: Branches represent deployment states, and the toolkit manages branch creation, merging, and pushing automatically.

4. **Hardcoded Values**: Some scripts contain hardcoded values that need customization:
   - GKE cluster names and zones
   - Project IDs
   - Git user email/name for commits

5. **Branch Naming**: There's a mix of `main` and `master` branch references that may need alignment depending on your repository conventions.

## Typical Workflow

1. Developers push changes to service repositories (dev branches)
2. Jenkins triggers `create-release-note` pipeline
3. `merger.py` determines if a new release branch is needed
4. `values-promotion.py` aggregates files from all service repos
5. `create-release-note.py` generates release notes comparing branches
6. Team reviews release notes and fills in target environment values
7. Jenkins triggers `generate-config` pipeline
8. `generate-config.py` applies changes to configuration files
9. `deploy.py` deploys services to the target environment
10. Process repeats for next environment in the chain
