# Hi, I'm Rana Nazar

[![Animated introduction: Hi, I'm Rana! Senior Data Engineer](https://readme-typing-svg.demolab.com?font=Fira+Code&pause=1000&color=855BF7&width=530&lines=Hi%2C+I%27m+Rana!;Senior+Data+Engineer;Cloud+Data+Integration+%26+ETL%2FELT)](https://git.io/typing-svg)

**Senior Data Engineer · Cloud Data Integration · ETL/ELT · Data Quality**

I build cloud data pipelines that bring together REST APIs, databases, and SFTP files for analytics and reporting. I use Python and SQL for ingestion, transformation, and validation, and apply DevOps practices to make pipelines reproducible and easier to maintain.

## From source data to trusted reporting

```mermaid
flowchart TD
    API["REST APIs"] --> Stage["Ingest and stage"]
    DB["SQL Server"] --> Stage
    Files["SFTP files"] --> Stage
    Stage --> Transform["Standardize and transform"]
    Transform --> Check{"Quality checks pass?"}
    Check -->|Yes| Publish["Publish curated datasets"]
    Check -->|No| Review["Investigate exceptions"]
    Review -->|Reprocess corrected records| Transform
    Publish --> Reports["BI dashboards and analytics"]
    classDef source fill:#ede9fe,stroke:#7c3aed,color:#251449
    classDef process fill:#dbeafe,stroke:#2563eb,color:#10264b
    classDef quality fill:#fef3c7,stroke:#b45309,color:#432705
    classDef output fill:#d1fae5,stroke:#047857,color:#042e24
    class API,DB,Files source
    class Stage,Transform process
    class Check,Review quality
    class Publish,Reports output
```

**A pipeline check I care about:** If a sales batch arrives twice, check the transaction keys before publishing and reconcile record counts and revenue totals against the source. That keeps duplicate transactions from inflating the dashboard.

## What I work on

- **Mortgage finance:** Azure-based ETL that combines REST API and SQL Server data for loan portfolio analytics, servicing performance, and credit risk reporting.
- **Healthcare insurance:** Databricks integration workflows for claims and eligibility data, plus Snowflake ELT migration and reconciliation against legacy datasets.
- **E-commerce:** AWS-based ELT that ingests SFTP files and prepares sales, product, and customer data for reporting.

## Technical toolkit

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-A91D22?style=for-the-badge&logo=microsoftsqlserver&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white) ![Databricks](https://img.shields.io/badge/Databricks-D43A26?style=for-the-badge&logo=databricks&logoColor=white) ![Snowflake](https://img.shields.io/badge/Snowflake-147B9F?style=for-the-badge&logo=snowflake&logoColor=white) ![Amazon S3](https://img.shields.io/badge/Amazon%20S3-3F792C?style=for-the-badge&logo=amazons3&logoColor=white) ![AWS Lambda](https://img.shields.io/badge/AWS%20Lambda-B65908?style=for-the-badge&logo=awslambda&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-146C9E?style=for-the-badge&logo=docker&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-623CE4?style=for-the-badge&logo=terraform&logoColor=white)

| Area | Tools and practices |
| --- | --- |
| Programming | Python, SQL, Pandas, SQLAlchemy, Shell |
| Cloud and data platforms | Azure, AWS, Databricks, Snowflake, SQL Server |
| Data integration and quality | ETL/ELT, REST APIs, SFTP, data modeling, validation, reconciliation |
| Analytics and reporting | Power BI, Tableau, Sisense, Plotly |
| Infrastructure and automation | Docker, Kubernetes, Terraform, Jenkins, GitLab CI/CD |

## Certifications and education

- AWS Certified DevOps Engineer – Professional
- AWS Certified Solutions Architect – Associate
- [AWS Certified Cloud Practitioner](https://www.credly.com/badges/eb049d31-599a-49fc-af52-7e2226c34325/public_url)
- HashiCorp Certified: Terraform Associate
- Master's degree in Data Analytics, The University of Texas at Arlington

[LinkedIn](https://www.linkedin.com/in/rana-nazar/) · [Medium](https://medium.com/rananzr)

## GitHub activity

![Rana's GitHub stats](https://github-readme-stats.vercel.app/api?username=ranazr&hideBorder&theme=radical&show_icons=true)
![Rana's most-used languages](https://github-readme-stats.vercel.app/api/top-langs?username=ranazr&hideBorder&layout=compact&theme=radical)

![Animated contribution snake](https://raw.githubusercontent.com/madushadhanushka/github-readme/output/github-contribution-snake.svg)

## Just for fun

![Developer jokes](https://readme-jokes.vercel.app/api?hideBorder&theme=dark&qColor=%23944bcc&aColor=%23bbdb51)
[![Quote card](https://quotes-github-readme.vercel.app/api?type=horizontal&hideBorder&theme=catppuccin_mocha)](https://github.com/piyushsuthar/github-readme-quotes)

![Profile views](https://komarev.com/ghpvc/?username=ranazr&style=flat-square&color=855bf7)

