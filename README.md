# Awesome-Cross-Cloud-Data-Sharing

## Top Cross-Cloud Data Sharing Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Open Data Sharing Protocols, Zero-Copy Multi-Cloud Data Exchange, Data Clean Rooms, Open Table Formats & Federated Data Catalogs*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Cross-Cloud Data Sharing**. These tools enable organizations to securely share live, governed datasets, tables, and AI artifacts across heterogeneous cloud providers (AWS, Azure, GCP) and compute engines without brittle ETL pipelines, duplicate storage, or vendor lock-in.

**Examples** include Databricks Data Sharing (Delta Sharing), Snowflake Data Sharing, AWS Data Exchange, Harbr, Revelate, Narrative, Crux, Bobsled, Vendia, and Dawiso (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for open data sharing protocols (`Delta Sharing`), open lakehouse table formats & REST catalogs (`Apache Iceberg`, `Apache Polaris`, `Unity Catalog`, `Apache XTable`), decentralized/sovereign data spaces (`Eclipse Dataspace Components`, `Ocean Protocol`), high-speed zero-copy transport (`Apache Arrow Flight`), and federated SQL/catalog engines (`Trino`, `DataHub`, `OpenMetadata`) — ideal for data architects, platform engineers, and enterprises building multi-cloud data exchanges.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Snowflake Secure Data Sharing & Marketplace](https://snowflake.com)**  
  Zero-copy cross-cloud data sharing and clean-room platform enabling live, governed dataset access across AWS, Azure, and Google Cloud without data movement.

- **[Databricks Data Sharing & Marketplace](https://databricks.com)**  
  Open, cross-platform data and AI asset sharing service built atop the open-source Delta Sharing protocol and Unity Catalog governance.

- **[AWS Data Exchange](https://amazon.com)**  
  Managed cloud data marketplace and delivery service allowing organizations to publish, subscribe to, and ingest third-party datasets directly into Amazon S3, Redshift, and Lake Formation.

- **[Bobsled](https://bobsled.co)**  
  Cross-cloud data sharing and delivery platform automating multi-destination replication and zero-copy shares across Snowflake, Databricks, BigQuery, Redshift, and S3.

- **[Harbr](https://harbrdata.com)**  
  Enterprise data commerce and multi-cloud data sharing platform providing white-label data marketplaces, governed data rooms, and automated data product delivery.

- **[Revelate](https://revelate.co)**  
  Data fulfillment and marketplace platform simplifying packaging, entitlement governance, and multi-cloud distribution of enterprise data products.

- **[Narrative](https://narrative.io)**  
  Data collaboration and commerce platform connecting buyers and sellers to stream, normalize, and govern cross-company datasets without custom ingestion pipelines.

- **[Crux](https://cruxdata.com)**  
  Managed external data integration and delivery network automating ingestion, normalization, and validation of thousands of third-party financial and market data feeds.

- **[Vendia](https://vendia.com)**  
  Real-time operational data sharing platform uniting cloud storage and distributed ledger consensus so multi-party partners share synchronized, auditable JSON datasets.

- **[Dawiso](https://dawiso.com)**  
  Collaborative data governance, lineage, and data product catalog platform enabling organizations to document, discover, and share trusted metadata across cloud stacks.

## Open-Source GitHub Projects

- **[Delta Sharing (Linux Foundation)](https://github.com)**  
  The industry's first open protocol for secure real-time exchange of large datasets across cloud platforms and compute engines using REST and pre-signed S3/GCS/ADLS URLs.

- **[Apache Iceberg](https://github.com)**  
  Open-source high-performance table format for huge analytic datasets enabling multiple engines (Spark, Trino, Flink, Snowflake, Databricks) to safely share the same cloud tables simultaneously.

- **[Apache Polaris (Incubating)](https://github.com)**  
  Open-source, vendor-neutral catalog implementation for Apache Iceberg supporting the Iceberg REST Catalog protocol, credential vending, and multi-engine cross-cloud interoperability.

- **[Unity Catalog (Open Source)](https://github.com)**  
  Open, multi-modal catalog for data and AI supporting tabular datasets (Delta, Iceberg, UniForm), unstructured volumes, functions, and open Delta Sharing APIs.

- **[Eclipse Dataspace Components (EDC)](https://github.com)**  
  Modular open-source framework implementing International Data Spaces (IDS) and Gaia-X standards for sovereign, policy-enforced cross-organizational data exchange.

- **[Apache XTable (formerly OneTable)](https://github.com)**  
  Omnidirectional metadata translator providing zero-copy interoperability across Apache Iceberg, Delta Lake, and Apache Hudi table formats for cross-platform sharing.

- **[Apache Arrow Flight & Flight SQL](https://github.com)**  
  High-performance, zero-copy RPC framework built on gRPC and columnar Arrow buffers for streaming massive datasets across clouds and languages at wire speed.

- **[Trino](https://github.com)**  
  Distributed SQL query engine engineered to federate and join live datasets across heterogeneous object stores, cloud warehouses, and relational databases without moving data.

- **[Project Nessie](https://github.com)**  
  Git-like transactional catalog for Apache Iceberg data lakes enabling teams to branch, tag, merge, and share isolated dataset snapshots across clouds.

- **[LakeFS](https://github.com)**  
  Open-source data version control layer providing Git-like branching, zero-copy cloning, and atomic data sharing over S3, GCS, and Azure Blob object storage.

- **[CKAN](https://github.com)**  
  The world's leading open-source data management and data portal platform for publishing, cataloging, indexing, and sharing open and enterprise datasets via APIs.

- **[DataHub](https://github.com)**  
  Modern open-source metadata platform and data product catalog facilitating cross-cloud dataset discovery, ownership governance, lineage, and access workflows.

- **[OpenMetadata](https://github.com)**  
  Unified open-source metadata repository, data quality profiler, and data collaboration workspace supporting cross-cloud schemas, glossary terms, and lineage.

- **[Ocean Protocol (ocean.py / Provider)](https://github.com)**  
  Open-source decentralized data exchange protocol enabling tokenized dataset publishing, access control, and Compute-to-Data privacy-preserving execution.

- **[BitDust / Dat / Hypercore Protocol](https://github.com)**  
  Peer-to-peer, cryptographically signed append-only log protocol for distributing and replicating versioned datasets directly between nodes without central cloud bottlenecks.

- **[MinIO](https://github.com)**  
  High-performance, Kubernetes-native S3-compatible object storage engine supporting active-active multi-site bucket replication and IAM STS federated access for cross-cloud sharing.

- **[DuckDB](https://github.com)**  
  In-process analytical SQL database capable of directly querying remote Parquet, Iceberg, and Delta Sharing endpoints over HTTPFS without downloading full files.

### Additional Strong Open-Source Options

- **[Apache Parquet](https://github.com)** as the universal open columnar file standard enabling zero-conversion cross-cloud dataset exchange.
- **[OpenFGA](https://github.com)** and **[Open Policy Agent (OPA)](https://github.com)** for fine-grained, attribute-based access control (ABAC) and dynamic row/column masking on shared data.
- **[Rclone](https://github.com)** for encrypted multi-cloud object synchronization across AWS S3, Google Cloud Storage, Azure Blob, and Cloudflare R2.
- **[dbt (Data Build Tool)](https://github.com)** for defining governed, tested public data product contracts (`dbt Contracts`) shared across downstream consumers.
- Many community **Data Clean Room (TEE / Differential Privacy — OpenDP / PySyft)** frameworks for privacy-preserving cross-company analytics without exposing raw PII.

**Frameworks for building custom systems**: Combine **Apache Iceberg + Apache Polaris / Unity Catalog** (open table & REST catalog layer), **Delta Sharing** (cross-cloud wire protocol), **LakeFS + MinIO** (versioned multi-cloud storage), **OpenMetadata / DataHub** (data product portal), and **OPA** (row/column access governance) for a sovereign Cross-Cloud Data Sharing platform.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Cross-cloud and cross-organizational data sharing must comply with regional data sovereignty, privacy, and cross-border transfer regulations (such as GDPR, CCPA/CPRA, HIPAA, and India's DPDP Act).

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Cross-Cloud-Data-Sharing&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Cross-Cloud-Data-Sharing_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Cross-Cloud-Data-Sharing_growth.svg">
  </picture>
</a>
