<div align="center">

# Hi, I'm Franz Monzales 👋

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=1000&color=00B36E&center=true&vCenter=true&width=700&lines=Software+Engineer+%E2%86%92+Data+Engineer;Python+%7C+SQL+%7C+dbt+%7C+Airflow+%7C+Snowflake;9+open-source+packages+on+PyPI" alt="Software Engineer to Data Engineer: Python, SQL, dbt, Airflow, Snowflake, and 9 open-source packages on PyPI" />

**Software engineer with 5+ years of shipping production systems, now focused on data engineering.**<br/>
I build pipelines and warehouses that are safe to re-run, tested, and built to stay correct.

🟢 **Open to:** Data Engineer · Forward Deployed Engineer · ETL / Data Warehouse roles (Remote / Philippines)

<a href="https://www.linkedin.com/in/franz-monzales"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:ikigamidevs@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://pypi.org/user/ikidevs/"><img src="https://img.shields.io/badge/PyPI-3775A9?style=for-the-badge&logo=pypi&logoColor=white" alt="PyPI" /></a>
<a href="https://twitter.com/ikigamidevs"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>

</div>

## 🧭 What I bring

I spent 5+ years as a full-stack web developer, and found I cared more about how data moved and stayed correct than about the UI on top of it.

- **API and backend design → ingestion:** resilient integration layers, packaged as [ikiapikit](https://github.com/ikidevz/ikiapikit)
- **Database design → data modeling:** Kimball, Data Vault 2.0 and 3NF warehouses
- **CI/CD discipline → orchestration:** idempotent pipelines instead of one-off scripts
- **End-to-end delivery:** APIs, databases, deployments and front ends, so I can take a system from requirements to running

## ⭐ Featured data projects

> Self-directed projects, mostly on synthetic data, so I could model realistic scale and edge cases (multi-subsidiary finance, regulatory reporting, PII) without touching real company data.

### [Enterprise Holdings Multi-Subsidiary Data Platform](https://github.com/ikidevz/Enterprise-Holdings-Multi-Subsidiary-Data-Platform)

![Enterprise Holdings data platform](https://raw.githubusercontent.com/ikidevz/Enterprise-Holdings-Multi-Subsidiary-Data-Platform/main/assets/image.png)

**Start here.** An end-to-end platform modeled on a 10-subsidiary conglomerate.

- Synthetic sources → Airflow ingestion → integration layer → conformed dbt marts → executive dashboards
- Idempotent by design: re-runs don't duplicate or corrupt data
- Covers finance, operations and group reporting

### [Data Modeling Demonstrations](https://github.com/ikidevz/Data-Modeling-Demonstrations)

![Data Modeling Demonstrations](https://raw.githubusercontent.com/ikidevz/Data-Modeling-Demonstrations/main/assets/cover.png)

Five runnable projects comparing **3NF, Star, Snowflake, One Big Table and Data Vault** on the same Medallion architecture.

- OLTP → incremental Bronze extraction → five dbt projects, orchestrated by five Airflow DAGs
- Runs fully local in Docker with separate OLTP and OLAP PostgreSQL servers

### More highlights

| Project | What it solves | Key tech |
|---|---|---|
| [PH Multi-Subsidiary Data Lakehouse](https://github.com/ikidevz/PH-Multi-Subsidiary-Data-Lakehouse) | Change data capture across subsidiaries | Debezium, Kafka, Airflow, Superset |
| [PH Banking AML](https://github.com/ikidevz/ETL_ph_banking_aml) | AML detection and reporting designed around BSP requirements | Data Vault 2.0, Snowflake Streams |
| [PH Port Congestion](https://github.com/ikidevz/ETL_ph_logistics_port_congestion) | Near-real-time port monitoring without external streaming | Kimball, Snowflake Dynamic Tables |
| [PH Corporate Finance FP&A](https://github.com/ikidevz/ETL_PH-Corporate-Finance-FP-A) | Budget variance, consolidated P&L, forecasts, cash flow | Snowflake, dbt, Airflow |

<details>
<summary><b>More pipelines and platforms</b></summary>
<br/>

- [PH Multi-Subsidiary Enterprise DW](https://github.com/ikidevz/ETL_PH-Multi-Subsidiary-Enterprise-Data-Warehouse): 5 subsidiaries unified through a 3NF integration layer
- [Landed Cost Calculator](https://github.com/ikidevz/Landed-Cost-Calculator-Logistic-Data-Pipeline): Kafka, Airflow, dbt and Metabase for PH import logistics
- [PH Port Congestion Monitor](https://github.com/ikidevz/PH-Port-Congestion-Monitor-Data-Pipeline): real-time and batch, Medallion architecture
- [Retail Medallion Pipeline](https://github.com/ikidevz/Retail-Medallion-Data-Pipeline): Bronze → Silver → Gold with Polars and a star schema
- [BSP-AMLA Compliance Pipeline](https://github.com/ikidevz/BSP-AMLA-Compliance-Suspicious-Transaction-Reporting-Pipeline): suspicious transaction detection and reporting
- [RemitFlowPH](https://github.com/ikidevz/RemitFlowPH): microservices remittance pipeline with TimescaleDB and Streamlit
- [ETL-Table-Driven](https://github.com/ikidevz/ETL-Table-Driven): metadata-driven framework for adding pipelines without code
- Streamlit and Plotly dashboards for supply chain, retail, cohorts, churn and marketing

</details>

## 🚀 Open-source tools on PyPI

<table>
<tr>
<td width="50%" valign="top">

**[IkiDataGenerator](https://github.com/ikidevz/IkiDataGenerator)**

<img src="https://raw.githubusercontent.com/ikidevz/IkiDataGenerator/refs/heads/main/assets/cover.png" width="100%" alt="IkiDataGenerator cover"/>

Synthetic data with <b>729 fields</b> across 22 categories. Reproducible seeds and 14 export formats, including CSV, JSON, SQL, Excel, Parquet and DuckDB.

```bash
pip install iki-data-generator
```

</td>
<td width="50%" valign="top">

**[ikiapikit](https://github.com/ikidevz/ikiapikit)**

<img src="https://raw.githubusercontent.com/ikidevz/ikiapikit/main/assets/cover.png" width="100%" alt="ikiapikit cover"/>

One client for REST and GraphQL APIs: auth, pagination, retries, rate limits, async streaming, DataFrames and file exports.

```bash
pip install ikiapikit
```

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[IkiProtect](https://github.com/ikidevz/IkiProtect)**

<img src="https://raw.githubusercontent.com/ikidevz/IkiProtect/main/assets/image.png" width="100%" alt="IkiProtect cover"/>

Finds PII and leaked secrets, then masks, hashes, encrypts, tokenizes or signs. Includes JWT support and key splitting, via CLI or Python.

```bash
pip install ikiprotect
```

</td>
<td width="50%" valign="top">

**[Iki_PII_Masker](https://github.com/ikidevz/Iki_PII_Masker)**

<img src="https://raw.githubusercontent.com/ikidevz/Iki_PII_Masker/main/assets/image.png" width="100%" alt="Iki_PII_Masker cover"/>

19 masking strategies and 18 file formats. Detects PII by column name or cell value, with reversible encryption, dry runs and output verification.

```bash
pip install iki-pii-masker
```

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[IkiSchema](https://github.com/ikidevz/IkiSchema)**

<img src="https://raw.githubusercontent.com/ikidevz/IkiSchema/main/assets/image.png" width="100%" alt="IkiSchema cover"/>

Infers schemas from DataFrames, databases and files, diffs them, and checks new data against a saved contract.

```bash
pip install ikischema
```

</td>
<td width="50%" valign="top">

**[IkiChunk](https://github.com/ikidevz/IkiChunk)**

<img src="https://raw.githubusercontent.com/ikidevz/IkiChunk/main/assets/image.png" width="100%" alt="IkiChunk cover"/>

Splits large files and processes the parts in parallel, with safe atomic writes and hash verification. No required dependencies.

```bash
pip install ikichunk
```

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Iki Data Governance](https://github.com/ikidevz/ikidgov-Iki-Data-Goverance)**

<img src="https://raw.githubusercontent.com/ikidevz/ikidgov-Iki-Data-Goverance/main/assets/image.png" width="100%" alt="Iki Data Governance cover"/>

Scans data sources, classifies columns and checks role-based access policies, configured through YAML per environment.

```bash
pip install ikidgov
```

</td>
<td width="50%" valign="top">

**[Iki_Scraper](https://github.com/ikidevz/Iki_Scraper)**

<img src="https://tdhghaslnufgtzjybhhf.supabase.co/storage/v1/object/public/content/Data%20Tools%20Scripts/Iki-Scraper/img_cover.png" width="100%" alt="Iki_Scraper cover"/>

Async Playwright scraping with structured and table extraction, change detection, resumable runs and sitemap discovery. <i>Not on PyPI yet.</i>

```bash
git clone https://github.com/ikidevz/Iki_Scraper.git
```

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[Iki_DQ_Check](https://github.com/ikidevz/Iki_DQ_Check)**

<img src="https://tdhghaslnufgtzjybhhf.supabase.co/storage/v1/object/public/content/Data%20Tools%20Scripts/Iki-DQ-Check/cover.png" width="100%" alt="Iki_DQ_Check cover"/>

25+ data quality checks in Lite, Standard and Advanced tiers, from the CLI or Python, for Pandas, Polars, DuckDB and SQL.

```bash
pip install iki-dq-check
```

</td>
<td width="50%" valign="top">

**[Iki-ETL-Table-Driven](https://github.com/ikidevz/Iki-ETL-Table-Driven)**

<img src="https://raw.githubusercontent.com/ikidevz/Iki-ETL-Table-Driven/main/assets/image.png" width="100%" alt="Iki-ETL-Table-Driven cover"/>

Extract → transform → validate → load described as config, across files and databases, with pandas or Polars, via CLI or Python.

```bash
pip install ikietl
```

</td>
</tr>
</table>

## 🛠️ Tech stack

| Area | Tools |
|---|---|
| **Languages** | Python, SQL, TypeScript |
| **Transformation and orchestration** | dbt, Apache Airflow, Docker |
| **Warehouses and databases** | Snowflake, PostgreSQL, TimescaleDB |
| **Processing and streaming** | Apache Spark, Apache Kafka, Debezium, Delta Lake, Polars, Pandas |
| **Data modeling** | Kimball, Data Vault 2.0, 3NF, Medallion |
| **Quality and governance** | Great Expectations, Iki_DQ_Check, PII handling |
| **Backend and web** | FastAPI, React, Next.js, Git, CI/CD, Heroku, Vercel, DigitalOcean |
| **Analytics** | Streamlit, Plotly, Superset, Metabase |

## 🧱 Software engineering foundations

- [FastAPI Backend Boilerplate](https://github.com/ikidevz/My-Own-FastAPI-Backend-Boilerplate): JWT auth, role-based permissions, idempotency keys, transactional outbox, signed webhooks and Prometheus metrics
- [Next.js Boilerplate](https://github.com/ikidevz/NextJS-Boilerplate): App Router, TypeScript, Tailwind CSS v4 and Zod-validated forms, with a clear feature-based structure

## 🎓 Certifications

- [Data Engineering Professional](https://www.coursera.org/account/accomplishments/professional-cert/1AT47XEDRYSM), DeepLearning.AI (Coursera)
- [Data Engineer Professional Certificate](https://learn.365datascience.com/certificates/DD-0FA99845A0/), 365 Data Science
- [IBM Data Science Specialization](https://www.coursera.org/account/accomplishments/specialization/2QEGUBE3VTFZ), IBM (Coursera)
- [IBM Data Analyst Specialization](https://www.coursera.org/account/accomplishments/specialization/7SNWN9YKGZVR), IBM (Coursera)
- [Data Scientist Certificate](https://learn.365datascience.com/certificates/DD-DFAA0CDAE2/), 365 Data Science
- [Data Analyst Certificate](https://learn.365datascience.com/certificates/DD-46F49544DE/), 365 Data Science

<details>
<summary><b>📈 GitHub stats</b></summary>
<br/>
<div align="center">

<img src="https://github-stats-extended.vercel.app/api?username=ikidevz&show_icons=true&theme=radical&hide_border=true&count_private=true" alt="GitHub Stats" height="165"/>
<img src="https://streak-stats.demolab.com/?user=ikidevz&theme=radical&hide_border=true" alt="GitHub Streak" height="165"/>
<img src="https://github-stats-extended.vercel.app/api/top-langs/?username=ikidevz&layout=compact&theme=radical&hide_border=true" alt="Top Languages" height="165"/>

</div>
</details>

---

<div align="center">
<i>💬 Hiring, or building a data platform or open-source data tool? Let's talk.</i>
</div>
