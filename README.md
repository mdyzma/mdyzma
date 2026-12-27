# Michal Dyzma

**Senior Data Engineer.** I build lakehouse platforms and Spark pipelines on Azure and AWS, and the services that put AI on top of them.

[midysmart.com](https://midysmart.com) · [LinkedIn](https://pl.linkedin.com/in/michal-dyzma-4341928a)

## What I do

- **Lakehouse on Azure:** Bronze/Silver/Gold pipelines with Spark on Databricks, turning wind farm IoT telemetry into Delta tables.
- **Lakehouse on AWS:** a serverless data plane on S3, Glue Data Catalog and Athena, replacing Aurora PostgreSQL.
- **GenAI platforms:** a modular Python SDK with OpenTelemetry tracing, and FastAPI and MCP services on EKS, deployed with Terraform.

14+ years in IT and software development. PhD in mathematical modelling and biomedical engineering.

## Stack

| | |
| --- | --- |
| **Data** | Spark, Databricks, Delta Lake, Snowflake, Airflow, Azure Data Factory |
| **Azure** | Data Lake, Synapse/Fabric, Service Bus |
| **AWS** | S3, Glue, Athena, Redshift, MWAA, Bedrock |
| **Languages** | Python (Pandas, Polars, FastAPI), SQL, Scala |
| **Platform** | Docker, Kubernetes, Terraform, GitHub Actions, Jenkins, MLflow |

## Selected projects

My Spark and lakehouse work is for clients, so it isn't public. These are my own projects:

- **[ai-second-brain](https://github.com/mdyzma/ai-second-brain)**: self-hosted search and chat over personal notes. A background worker indexes the notes into PostgreSQL, search combines full text with pgvector, and local models answer with sources. *Python, FastAPI, PostgreSQL, React*
- **[audiobook-factory](https://github.com/mdyzma/audiobook-factory)**: a resumable pipeline that turns an ebook into an audiobook in a cloned voice, with JSON Schema contracts for its data. *Python, XTTS-v2, WhisperX*
- **[homelab](https://github.com/mdyzma/homelab)**: my Proxmox servers as code. Terraform creates the containers and Ansible configures the host. *Terraform, Ansible, ZFS*
- **[yapco](https://github.com/mdyzma/yapco)**: a designer for printable planners that works offline and exports PDF. *TypeScript, Next.js, Docker*
