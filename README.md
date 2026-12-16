<p align="center">
  <img src="assets/banner.svg" alt="Awesome Cross-Cloud Data Sharing Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cross-Cloud-Data-Sharing/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cross-Cloud-Data-Sharing?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cross-Cloud-Data-Sharing/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌐 Awesome Cross-Cloud Data Sharing

**Curated List of SaaS Platforms & Open-Source GitHub Projects for Multi-Cloud Data Exchange**  
*Focused on Open Data Sharing Protocols, Zero-Copy Multi-Cloud Data Exchange, Data Clean Rooms, Open Table Formats & Federated Data Catalogs*  
**Last updated: December 2026**

This repository tracks leading **SaaS data sharing platforms** and **open-source projects** for **Cross-Cloud Data Sharing**. These tools enable organizations to securely share live, governed datasets, lakehouse tables, and AI artifacts across heterogeneous cloud providers (**AWS, Azure, Google Cloud**) and compute engines without brittle ETL pipelines, duplicate storage, or vendor lock-in.

Whether you are a data architect, platform engineer, or enterprise building a multi-cloud data marketplace, this guide covers open data sharing protocols (`Delta Sharing`), open lakehouse table formats & REST catalogs (`Apache Iceberg`, `Apache Polaris`, `Unity Catalog`, `Apache XTable`), sovereign data spaces (`Eclipse Dataspace Components`), high-speed zero-copy transport (`Apache Arrow Flight`), and federated SQL/catalog engines (`Trino`, `DataHub`, `OpenMetadata`).

🤝 **Contributions welcome!** Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)

---

## 📊 Sector Overview & Market Dynamics

The global data exchange and cross-cloud data sharing market is valued at approximately **$6.5 billion to $9.9 billion in 2026** (expanding at a **16%–25% CAGR**), driven by enterprise multi-cloud adoption, AI data pipelines, and zero-copy lakehouse architectures that eliminate costly cloud egress fees.  

The sector exhibits a **hybrid market structure**: it is **highly concentrated at the top** among hyperscalers (AWS, Azure, GCP) and data cloud giants (Snowflake, Databricks) that control core infrastructure, yet **fragmented at the edge** across open table formats (Apache Iceberg, Delta Lake), regional sovereign data spaces, and specialized B2B data commerce middleware.

---

## ☁️ SaaS / Hosted Platforms

*Sorted descending by company revenue / valuation.*

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Revenue / Valuation |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Data Exchange](https://amazon.com)** | Managed cloud data marketplace and delivery service for publishing, subscribing to, and ingesting third-party datasets into S3, Redshift, and Lake Formation. | **$0/mo** platform fee for consumers (pay provider dataset price + S3/Athena usage); **~3% fulfillment fee** + hourly data grant fees for providers. | **1,000+ forever-free public datasets** available in catalog (standard AWS S3/egress rates apply if exported). | **$100B+ ARR** (AWS segment) / **$2T+ parent market cap** |
| **[Databricks Data Sharing & Marketplace](https://databricks.com)** | Open, cross-platform data and AI asset sharing service built atop the open-source Delta Sharing protocol and Unity Catalog governance. | **~$0.10–$0.75+ per DBU** on Premium Tier (pay-as-you-go compute + underlying cloud storage). | **14–30 day Free Trial** with **$400 in credits**; plus **Forever-Free Edition** (1 serverless 2X-Small SQL warehouse, max 5 concurrent job tasks, no GPUs). | **$190B valuation** / **$7B+ ARR** |
| **[Snowflake Secure Data Sharing & Marketplace](https://snowflake.com)** | Zero-copy cross-cloud data sharing and clean-room platform enabling live, governed dataset access across AWS, Azure, and GCP without data movement. | **$2.00 per credit** on Standard Tier + **~$23/TB/month** on-demand compressed storage. | **30-day Free Trial** with **$400 in free usage credits** (whichever expires first; no forever-free tier). | **$40B–$60B+ market cap** / **$3B+ ARR** |
| **[Crux](https://cruxdata.com)** | Managed external data integration and delivery network automating ingestion, normalization, and validation of thousands of third-party financial and market data feeds. | **~$2,000+/month** estimated enterprise subscription & pipeline-volume tier. | **14–30 day custom pilot** via sales (no self-serve forever-free tier). | **~$19M–$20M est. ARR** / **$115M+ funding** |
| **[Harbr](https://harbrdata.com)** | Enterprise data commerce and multi-cloud data sharing platform providing white-label data marketplaces, governed data rooms, and automated data product delivery. | **~$2,500+/month** estimated enterprise subscription + transaction-based tiers. | **Guided enterprise POC / demo** via sales (no self-serve free tier). | **~$10M+ est. ARR** / **$51M+ funding** |
| **[Bobsled](https://bobsled.co)** | Cross-cloud data sharing and delivery platform automating multi-destination replication and zero-copy shares across Snowflake, Databricks, BigQuery, Redshift, and S3. | **~$1,000+/month** estimated starting commercial tier based on cloud workloads & destinations. | **Custom POC / trial** via sales (no self-serve free tier). | **$87M valuation** / **~$6.3M est. ARR** |
| **[Vendia](https://vendia.com)** | Real-time operational data sharing platform uniting cloud storage and distributed ledger consensus for synchronized, auditable multi-party JSON datasets. | **$19/user/month** on Pro Plan (minimum seat requirement applies). | **Forever-Free Tier ($0/month)**: limited to **1 user, 1 MCP gateway**, and basic API/S3 bucket limits. | **$50.6M total funding** (Series B) |
| **[Revelate](https://revelate.co)** | Data fulfillment and marketplace platform simplifying packaging, entitlement governance, and multi-cloud distribution of enterprise data products. | **~$1,500+/month** estimated starting package based on integration scope and distribution volume. | **Custom sales-led POC** (no self-serve free tier). | **$20M–$28M total funding** / **<$5M est. ARR** |
| **[Narrative](https://narrative.io)** | Data collaboration and commerce platform connecting buyers and sellers to stream, normalize, and govern cross-company datasets without custom ingestion pipelines. | **~$500+/month** estimated starting platform & data-transaction tier. | **14-day guided trial / demo** via sales (no forever-free tier). | **~$1M–$5M est. ARR** (Private) |
| **[Dawiso](https://dawiso.com)** | Collaborative data governance, lineage, and data product catalog platform enabling organizations to document, discover, and share trusted metadata across cloud stacks. | **€445/month** on Standard Plan (covers initial user seat blocks). | **14-day free trial / demo** available upon request (no forever-free tier). | **Bootstrapped / Unfunded** (Private SaaS) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted descending by GitHub Stars_Count. Click any Stars_Badge to view stargazers.*

- **[Rclone](https://github.com/rclone/rclone)** [![GitHub Repo stars](https://img.shields.io/github/stars/rclone/rclone?style=social&color=white)](https://github.com/rclone/rclone/stargazers)  
  Encrypted multi-cloud object synchronization and transfer tool supporting AWS S3, Google Cloud Storage, Azure Blob, and Cloudflare R2.

- **[MinIO](https://github.com/minio/minio)** [![GitHub Repo stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance, Kubernetes-native S3-compatible object storage engine supporting active-active multi-site bucket replication and IAM STS federated access for cross-cloud sharing.

- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  In-process analytical SQL database capable of directly querying remote Parquet, Iceberg, and Delta Sharing endpoints over HTTPFS without downloading full files.

- **[Apache Arrow & Arrow Flight](https://github.com/apache/arrow)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/arrow?style=social&color=white)](https://github.com/apache/arrow/stargazers)  
  High-performance, zero-copy RPC framework (Arrow Flight & Flight SQL) built on gRPC and columnar Arrow buffers for streaming massive datasets across clouds at wire speed.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata repository, data quality profiler, and data collaboration workspace supporting cross-cloud schemas, glossary terms, and lineage.

- **[dbt (Data Build Tool)](https://github.com/dbt-labs/dbt-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Transformation framework for defining governed, tested public data product contracts (`dbt Contracts`) shared across downstream multi-cloud consumers.

- **[Trino](https://github.com/trinodb/trino)** [![GitHub Repo stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Distributed SQL query engine engineered to federate and join live datasets across heterogeneous object stores, cloud warehouses, and relational databases without moving data.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub Repo stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Modern open-source metadata platform and data product catalog facilitating cross-cloud dataset discovery, ownership governance, lineage, and access workflows.

- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers)  
  General-purpose policy engine for fine-grained, attribute-based access control (ABAC) and dynamic row/column masking on shared cross-cloud datasets.

- **[Apache Iceberg](https://github.com/apache/iceberg)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  Open-source high-performance table format for huge analytic datasets enabling multiple engines (Spark, Trino, Flink, Snowflake, Databricks) to safely share the same cloud tables simultaneously.

- **[OpenFGA](https://github.com/openfga/openfga)** [![GitHub Repo stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers)  
  High-performance, relationship-based authorization (ReBAC) engine inspired by Google Zanzibar for governing multi-tenant dataset entitlements.

- **[LakeFS](https://github.com/treeverse/lakeFS)** [![GitHub Repo stars](https://img.shields.io/github/stars/treeverse/lakeFS?style=social&color=white)](https://github.com/treeverse/lakeFS/stargazers)  
  Open-source data version control layer providing Git-like branching, zero-copy cloning, and atomic data sharing over S3, GCS, and Azure Blob object storage.

- **[CKAN](https://github.com/ckan/ckan)** [![GitHub Repo stars](https://img.shields.io/github/stars/ckan/ckan?style=social&color=white)](https://github.com/ckan/ckan/stargazers)  
  The world's leading open-source data management and data portal platform for publishing, cataloging, indexing, and sharing open and enterprise datasets via APIs.

- **[Unity Catalog (Open Source)](https://github.com/unitycatalog/unitycatalog)** [![GitHub Repo stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open, multi-modal catalog for data and AI supporting tabular datasets (Delta, Iceberg, UniForm), unstructured volumes, functions, and open Delta Sharing APIs.

- **[Hypercore Protocol](https://github.com/hypercore-protocol/hypercore)** [![GitHub Repo stars](https://img.shields.io/github/stars/hypercore-protocol/hypercore?style=social&color=white)](https://github.com/hypercore-protocol/hypercore/stargazers)  
  Peer-to-peer, cryptographically signed append-only log protocol for distributing and replicating versioned datasets directly between nodes without central cloud bottlenecks.

- **[Apache Parquet](https://github.com/apache/parquet-format)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/parquet-format?style=social&color=white)](https://github.com/apache/parquet-format/stargazers)  
  Universal open columnar file standard enabling zero-conversion cross-cloud dataset exchange across virtually every analytics engine.

- **[Apache Polaris (Incubating)](https://github.com/apache/polaris)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers)  
  Open-source, vendor-neutral catalog implementation for Apache Iceberg supporting the Iceberg REST Catalog protocol, credential vending, and multi-engine cross-cloud interoperability.

- **[Project Nessie](https://github.com/projectnessie/nessie)** [![GitHub Repo stars](https://img.shields.io/github/stars/projectnessie/nessie?style=social&color=white)](https://github.com/projectnessie/nessie/stargazers)  
  Git-like transactional catalog for Apache Iceberg data lakes enabling teams to branch, tag, merge, and share isolated dataset snapshots across clouds.

- **[Apache XTable (Incubating)](https://github.com/apache/incubator-xtable)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/incubator-xtable?style=social&color=white)](https://github.com/apache/incubator-xtable/stargazers)  
  Omnidirectional metadata translator providing zero-copy interoperability across Apache Iceberg, Delta Lake, and Apache Hudi table formats for cross-platform sharing.

- **[Delta Sharing (Linux Foundation)](https://github.com/delta-io/delta-sharing)** [![GitHub Repo stars](https://img.shields.io/github/stars/delta-io/delta-sharing?style=social&color=white)](https://github.com/delta-io/delta-sharing/stargazers)  
  The industry's first open protocol for secure real-time exchange of large datasets across cloud platforms and compute engines using REST and pre-signed S3/GCS/ADLS URLs.

- **[Eclipse Dataspace Components (EDC)](https://github.com/eclipse-edc/Connector)** [![GitHub Repo stars](https://img.shields.io/github/stars/eclipse-edc/Connector?style=social&color=white)](https://github.com/eclipse-edc/Connector/stargazers)  
  Modular open-source framework implementing International Data Spaces (IDS) and Gaia-X standards for sovereign, policy-enforced cross-organizational data exchange.

- **[Ocean Protocol (ocean.py)](https://github.com/oceanprotocol/ocean.py)** [![GitHub Repo stars](https://img.shields.io/github/stars/oceanprotocol/ocean.py?style=social&color=white)](https://github.com/oceanprotocol/ocean.py/stargazers)  
  Open-source decentralized data exchange protocol enabling tokenized dataset publishing, access control, and Compute-to-Data privacy-preserving execution.

### 🧩 Blueprint for Building Custom Open-Source Cross-Cloud Systems

Combine **Apache Iceberg + Apache Polaris / Unity Catalog** (open table & REST catalog layer), **Delta Sharing** (cross-cloud wire protocol), **LakeFS + MinIO** (versioned multi-cloud storage), **OpenMetadata / DataHub** (data product portal), and **OPA / OpenFGA** (row/column access governance) for a sovereign Cross-Cloud Data Sharing platform.

---

## 🤝 How to Contribute

1. Fork the repository.
2. Add or edit entries in `README.md` (follow the existing table/list format).
3. Include: name, official link, 1–2 sentence description, and pricing/Stars_Badge details.
4. Submit a Pull Request with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## 💖 Support

Thank you for exploring **Awesome Cross-Cloud Data Sharing**! 🙏 If this repository helped you discover a tool, protocol, or architecture:

- ⭐ **Star** this repository to help others find it
- 🍴 **Fork** it to customize or contribute updates
- 📢 **Share** it with your team and data engineering community
- ☕ **Buy me a coffee / Sponsor**: [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Cross-cloud and cross-organizational data sharing must comply with regional data sovereignty, privacy, and cross-border transfer regulations (such as GDPR, CCPA/CPRA, HIPAA, and India's DPDP Act).

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cross-Cloud-Data-Sharing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cross-Cloud-Data-Sharing&type=date&legend=top-left)

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Cross-Cloud-Data-Sharing&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Cross-Cloud-Data-Sharing_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Cross-Cloud-Data-Sharing_growth.svg">
  </picture>
</a>
