# Azure Synapse External Table with ADLS Gen2

## 📌 Project Overview

This project demonstrates how to query external data stored in Azure Data Lake Storage Gen2 (ADLS Gen2) using Azure Synapse Serverless SQL and External Tables.

The solution showcases secure access using Managed Identity and Database Scoped Credentials without physically loading data into Synapse.

This project highlights fundamental Azure Data Engineering concepts including:

- ADLS Gen2 (Hierarchical Namespace)
- Serverless SQL Pool
- External Data Sources
- External File Formats
- External Tables
- Managed Identity Authentication
- Schema-on-read architecture

---

## 🏗 Architecture Overview

1. Data is stored in ADLS Gen2 container (`rawdata`)
2. Azure Synapse Workspace connects to ADLS
3. Database Scoped Credential enables secure authentication
4. External Data Source references the Data Lake
5. External File Format defines CSV structure
6. External Table maps schema to the external file
7. Data is queried using standard SQL



---

