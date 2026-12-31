<div id="header" align="center">
  <img src="https://media.giphy.com/media/qgQUggAC3Pfv687qPC/giphy.gif" width="300"/>

  <h1>Hi there, I'm Marcos Vinicius 👋</h1>
  <p><strong>Senior Data Engineer & Tech Lead | Multi-Cloud Data Architecture & AI-Assisted Engineering</strong></p>

  <div id="social-networks">
    <a href="https://www.linkedin.com/in/marcos-v-simao/" target="_blank">
      <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn Badge">
    </a>
    <a href="mailto:mksouzza@gmail.com" target="_blank">
      <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail Badge">
    </a>
  </div>
</div>

<hr>

### :man_technologist: About Me

Senior Data Engineer & Tech Lead focused on designing scalable data architectures, leading multi-cloud migrations across **GCP, Azure, Snowflake, and Databricks**, and driving technical delivery across engineering teams.

I specialize in bridging **rigorous software engineering practices with data platforms**, with hands-on leadership deploying **deterministic AI-driven engineering (`.py-First + Surgical LLMs`)** to eliminate operational waste (FinOps), ensure automated governance, and accelerate enterprise analytical pipelines.

- :round_pushpin: Based in Curitiba, Brazil — collaborating with global stakeholders across North America, Europe, and Latin America.
- :mortar_board: B.S. in **Electronic Engineering** from UTFPR (Universidade Tecnológica Federal do Paraná).
- :speech_balloon: Languages: **English** (Fluent / Bilingual), **Portuguese** (Native), Spanish & German (Basic).
- :chart_with_upwards_trend: Proven track record in critical performance tuning, FinOps (R$ 770k+ in validated savings), and production-grade automation.

<hr>

### :rocket: Key Highlights & Business Impact

* 🤖 **Deterministic AI Re-Engineering:** Replaced brittle LLM multi-agent chains with a deterministic `.py-First + Surgical LLM` architecture, cutting cycle time from 12h 20m to 2m 38s (**280x speedup**), slashing tokens by **98–100%**, and raising architectural compliance from 71.4% to 100%.
* 📊 **Strategic Backlog & Critical Path Analysis:** Mapped 6-layer dependency graphs across 2,410 active PBIs, resolving cascading blockers across 600+ cards and preserving ~4,530 engineering hours (**~R$ 773k ROI**).
* ⚡ **Performance Tuning & FinOps:** Refactored mission-critical financial processing pipelines at **ExxonMobil** (60x speedup, from 4h+ to under 20 mins) and resolved high-load extraction bottlenecks at **CI&T** with a 99.6% visual payload reduction (from 23.3 GB down to 95 MB across 431k bots).

<hr>

### :hammer_and_wrench: Languages and Tools

<div id="languagesAndTools" align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/python/python-original.svg" alt="Python" height="42" width="42"/>
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/apachespark/apachespark-original.svg" alt="Spark" height="42" width="42"/>
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/apachekafka/apachekafka-original.svg" alt="Kafka" height="42" width="42"/>
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/googlecloud/googlecloud-original.svg" alt="Google Cloud" height="42" width="42"/>
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/azure/azure-original.svg" alt="Azure" height="42" width="42"/>
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" height="42" width="42"/>
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/terraform/terraform-original.svg" alt="Terraform" height="42" width="42"/>
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original.svg" alt="Docker" height="42" width="42"/>
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/bash/bash-original.svg" alt="Bash" height="42" width="42"/>
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/git/git-original.svg" alt="Git" height="42" width="42"/>
</div>

<br/>

| Domain | Stack & Platforms |
| :--- | :--- |
| **Cloud & Warehouses** | Google Cloud (BigQuery, Cloud Composer, GCS, Pub/Sub), Azure (ADF, Synapse, ADLS Gen2), Snowflake, Databricks |
| **Data Engineering & Streaming** | PySpark, Delta Lake, Apache Kafka, Redpanda, PostgreSQL, SQL Server |
| **Orchestration & Modeling** | Apache Airflow (Astronomer Astro CLI), dbt Core, Dataform |
| **Enterprise, ERP & CRM Integration** | SAP HANA, SAP BRIM, SAP CPI, HubSpot |
| **DevOps & Practices** | Terraform (IaC), Docker, CI/CD (GitHub Actions, Azure DevOps), Pytest, FinOps |

<hr>

### :globe_with_meridians: Open-Source Data Platform Ecosystem

All repositories below are designed as a connected **Internal Developer Platform (IDP) for Data** — combining **Infrastructure as Code**, **Shift-Left FinOps Guardrails**, **Deterministic AI Skills**, and **Production Data Workloads**:

```mermaid
flowchart TB
    subgraph GOV["Governance & IaC"]
        IAC["github-iac\n(Terraform + HCP Remote State)"]
    end

    subgraph GUARD["Shift-Left Guardrails & AI"]
        FG["data-pr-finops-guard\n(SQL/PySpark PR Gate)"]
        AS["agent-skills\n(.py-First + Surgical LLM Skills)"]
    end

    subgraph DATA["Data Platform Workloads"]
        LH["realtime-messaging-lakehouse\n(GCP Terraform + PySpark + Delta)"]
        AF["airflow-data-orchestrator\n(Airflow + Astro CLI + Quality Gates)"]
        DW["commodities-data-warehouse\n(dbt + PostgreSQL + Streamlit)"]
    end

    IAC -- "manages repos, rulesets & labels" --> FG & AS & LH & AF & DW
    FG -- "protects PRs via GitHub Actions" --> LH & DW
    AS -- "standardizes AI-assisted delivery" --> LH & AF & DW
```

<hr>

### :package: Featured Projects

- 🏗️ **[GitHub-as-Code Platform (`github-iac`)](https://github.com/mvsimao/github-iac):** Self-managed Terraform platform backed by **HCP Terraform** remote state — governs repositories, branch protection rulesets, Dependabot alerts, and standard labels with mocked `terraform test`, `tflint`, and `Trivy` CI.
- 🛡️ **[Data PR FinOps Guard](https://github.com/mvsimao/data-pr-finops-guard):** Shift-Left FinOps & data safety guardrail (`sqlglot` + Python AST) for BigQuery, Snowflake, Databricks, dbt, Dataform, and PySpark PRs — usable as CLI, GitHub Action, and Agent Skill (actively dogfooded across my data repos).
- 🤖 **[Autonomous Data Platform Modernization Suite](https://github.com/mvsimao/agent-skills):** Enterprise automation framework for large-scale Databricks (Spark/Delta) to GCP (BigQuery + Dataform + Airflow) migrations via deterministic tooling and surgical LLM code generation.
- 🌊 **[Real-Time Omnichannel Messaging Lakehouse](https://github.com/mvsimao/realtime-messaging-lakehouse):** End-to-end streaming data platform implementing Medallion architecture using Terraform, Redpanda/Kafka, PySpark, Delta Lake, and BigQuery.
- 🌪️ **[Modern Data Stack Orchestrator](https://github.com/mvsimao/airflow-data-orchestrator):** Centralized workflow orchestration and data quality validation hub built with Apache Airflow, Astronomer Astro CLI, Docker, and Pytest.
- 📈 **[Commodities Data Warehouse & Analytics](https://github.com/mvsimao/commodities-data-warehouse):** Full-cycle ELT financial market analytics platform featuring automated ingestion, dbt dimensional modeling on PostgreSQL, and Streamlit visualization.

<hr>

### :fire: GitHub Stats

<div align="center">
  <a href="https://github.com/mvsimao" id="stats">
    <img height="150em" src="https://github-stats-extended.vercel.app/api?username=mvsimao&show_icons=true&theme=github_dark&hide_border=true&hide_rank=true&include_all_commits=true&hide=contribs,issues" alt="GitHub Stats"/>
    <img height="150em" src="https://github-stats-extended.vercel.app/api/top-langs/?username=mvsimao&layout=compact&theme=github_dark&hide_border=true&exclude_repo=Arduino,SAM,Bomberman_v0.2,Simulador-Sorteio-Copa-2018,Relampago-Marquinhos,Truco,Tetris,Microprocessador,m5stack-spotify-companion&size_weight=0.5&count_weight=0.5&langs_count=6" alt="Top Languages"/>
  </a>
</div>
