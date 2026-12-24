![Awesome Enterprise Information Management (EIM) Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Information-Management-EIM/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Enterprise-Information-Management-EIM?style=flat-square&logo=github" alt="GitHub stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Information-Management-EIM/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ðŸ¢ Awesome Enterprise Information Management (EIM)

> **Curated List of Top Enterprise Information Management (EIM) SaaS Platforms & Open-Source GitHub Projects**  
> *Active Metadata Catalogs & Data Governance â€¢ Master Data Management (MDM) â€¢ Enterprise Content Management (ECM) â€¢ Data Quality & Lineage â€¢ PII Privacy Compliance*  
> **Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Information Management (EIM)**. These platforms govern both structured and unstructured corporate information across its entire lifecycleâ€”uniting Master Data Management (MDM) golden records, active metadata catalogs and column-level lineage, Enterprise Content Management (ECM) and records retention, automated data quality validation, and PII privacy governance.

**Enterprise Leaders** include IBM InfoSphere, SAP Enterprise Information Management, OpenText Content Cloud, Informatica IDMC, Qlik Talend Cloud, Precisely, Boomi, Collibra, Alation, and Ataccama ONE.

**Open-Source Emphasis**: Heavily expanded with major active projects for self-hostingâ€”covering document & content management (Paperless-ngx, Nextcloud), active metadata catalogs & lineage (OpenMetadata, DataHub, Amundsen, Unity Catalog, OpenLineage, Marquez, Apache Atlas, Apache Polaris, Egeria), data quality & privacy (Microsoft Presidio, Great Expectations, Soda Core), and MDM/entity resolution (Pimcore, Splink, Zingg, OpenRefine, CKAN)â€”ideal for CDOs, information architects, data governance leads, and enterprise engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## ðŸ“‘ Table of Contents
- [ðŸ“Š Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [â˜ï¸ SaaS/Hosted Platforms](#ï¸-saashosted-platforms)
- [ðŸ’» Open-Source GitHub Projects](#-open-source-github-projects)
- [â­ Star History](#-star-history)
- [ðŸ¤ How to Contribute](#-how-to-contribute)
- [âš–ï¸ Disclaimer](#ï¸-disclaimer)

## ðŸ“Š Sector Overview & Market Dynamics

The global **Enterprise Information Management (EIM)** market is estimated at **$80Bâ€“$150B** in 2025â€“2026 (growing at a **14.5%â€“20.5% CAGR**), propelled by cloud migration, AI/LLM data readiness, and strict privacy regulations (GDPR, CCPA). The market is **moderately concentrated** at the topâ€”where hyperscalers and enterprise incumbents (IBM, SAP, OpenText, Informatica) command major enterprise budgetsâ€”while remaining **highly fragmented** across specialized cloud-native startups and open-source tools for data quality, lineage, and metadata cataloging.

## â˜ï¸ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[IBM InfoSphere & IBM Knowledge Catalog](https://ibm.com)** | Enterprise information integration, Master Data Management (MDM), InfoSphere DataStage ETL, and active metadata governance platform for hybrid cloud environments. | ~$25,440/year (Essentials/Standard tier on AWS Marketplace) | 30-day free trial (Cloud Pak for Data); Lite tier limited to 1 primary catalog and capped non-connection assets | $67.54B annual revenue |
| **[SAP Enterprise Information Management (EIM & Datasphere)](https://sap.com)** | Enterprise information governance suite uniting SAP Master Data Governance (MDG), SAP Information Steward data quality, Data Services ETL, and SAP Datasphere semantic cataloging. | Consumption-based Capacity Units (CUs) via SAP BTP (Pay-As-You-Go / CPEA) | 30-day basic trial (shared tenant with sample data; excludes admin rights, MDM, and full production features) | ~$41.6B (â‚¬36.8B) annual revenue |
| **[OpenText Content Cloud & Extended ECM](https://opentext.com)** | Industry-leading Enterprise Information Management suite governing unstructured content, records lifecycle compliance, digital archiving, and SAP/Salesforce document integration. | ~$580/user/year (Express Plan X1) | 30-day free trial (Core Content), limited to 1 GB storage per user | $5.25B annual revenue |
| **[Informatica Intelligent Data Management Cloud (IDMC)](https://informatica.com)** | Comprehensive cloud EIM platform powered by CLAIRE AI offering Master Data Management (MDM), Cloud Data Governance & Catalog, Data Quality, and high-scale Data Integration. | ~$100,000+/year (baseline enterprise IPU bundle on AWS Marketplace) | Free Data Loader ($0, up to 20M rows/month or ~10 compute hours); 14-day Pro trial for IDMC modules | $1.64B annual revenue |
| **[Qlik Talend Cloud (Data Integration & Quality)](https://qlik.com)** | Unified EIM platform combining real-time CDC data integration, automated data quality profiling, Talend Trust Scoreâ„¢, and active metadata cataloging. | ~$6,000/year (Starter Edition, 12-month contract) | 14-day free trial (no credit card required); Starter tier capped at 50 GB data moved/month | ~$700Mâ€“$750M+ annual revenue |
| **[Precisely (Data Integrity Suite)](https://precisely.com)** | Enterprise data integrity platform uniting Master Data Management, data quality, data governance, spatial location intelligence, and curated data enrichment. | Modular annual subscription (custom quote; contract management starts ~$49/user/month) | Free developer/API trial account (sandbox only, restricted transaction throughput; enterprise suite via PoC only) | ~$600Mâ€“$750M annual revenue ($3.5B valuation) |
| **[Boomi Enterprise Platform](https://boomi.com)** | Cloud-native iPaaS and information management suite combining low-code application/data integration, Master Data Hub synchronization, API management, and B2B/EDI workflows. | $99/month (Pay-As-You-Go) + ~$0.05 per Boomi Message | 30-day free trial (core integration, low-code mapping, and basic API management) | $500M+ ARR ($4B valuation) |
| **[Collibra Data Intelligence Platform](https://collibra.com)** | Enterprise data governance, active metadata catalog, automated lineage, and data privacy platform providing business glossaries, stewardship workflows, and AI governance policies. | ~$150,000â€“$170,000/year (baseline enterprise entry package on AWS Marketplace) | No self-serve free trial or free tier (guided sales PoC only; standard packages include ~20 Creator seats & unlimited Viewers) | $100M+ ARR ($5.25B valuation) |
| **[Alation](https://alation.com)** | Enterprise data intelligence and active data catalog platform featuring behavioral usage analytics, automated lineage, policy management, and AI-assisted data discovery. | ~$60,000/year (base platform on AWS Marketplace; ~$150,000â€“$200,000+/year typical rollout) | No self-serve free trial or free tier (guided sales PoC only; restricted user seats and data source connectors) | $100Mâ€“$110M+ ARR ($1.7B valuation) |
| **[Ataccama ONE](https://ataccama.com)** | AI-powered unified data management platform combining automated data quality, Master Data Management, reference data, data catalog, and lineage in a single fabric. | ~$90,000/year (entry-level Essential tier; ~$133,100/year median contract) | No self-serve free trial or free tier (guided sales PoC only; unlimited read-only consumers on paid plans) | ~$60Mâ€“$95M est. annual revenue ($550M valuation) |



## 💻 Open-Source GitHub Projects

- **[Paperless-ngx (`paperless-ngx/paperless-ngx`)](https://github.com/paperless-ngx/paperless-ngx)** [![GitHub stars](https://img.shields.io/github/stars/paperless-ngx/paperless-ngx?style=social&color=white)](https://github.com/paperless-ngx/paperless-ngx/stargazers)  
  Leading self-hosted open-source document management system featuring Tesseract OCR, ML-based correspondent/tag classification, immutable archiving, and instant full-text search.

- **[Nextcloud Server (`nextcloud/server`)](https://github.com/nextcloud/server)** [![GitHub stars](https://img.shields.io/github/stars/nextcloud/server?style=social&color=white)](https://github.com/nextcloud/server/stargazers)  
  Self-hosted enterprise content collaboration and file-sync platform with granular access controls, retention policies, e-discovery, and compliance auditing.

- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com/open-metadata/OpenMetadata)** [![GitHub stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Flagship unified open-source metadata repository, data catalog, and governance platform featuring end-to-end column-level lineage, business glossaries, data quality profiling, and RBAC policies.

- **[DataHub (`datahub-project/datahub`)](https://github.com/datahub-project/datahub)** [![GitHub stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Extensible, stream-based open-source metadata platform originally created at LinkedIn for enterprise data discovery, federated governance, impact analysis, and domain ownership.

- **[Microsoft Presidio (`microsoft/presidio`)](https://github.com/microsoft/presidio)** [![GitHub stars](https://img.shields.io/github/stars/microsoft/presidio?style=social&color=white)](https://github.com/microsoft/presidio/stargazers)  
  Open-source context-aware PII detection, anonymization, and redaction engine for structured text, unstructured documents, and images.

- **[OpenRefine (`OpenRefine/OpenRefine`)](https://github.com/OpenRefine/OpenRefine)** [![GitHub stars](https://img.shields.io/github/stars/OpenRefine/OpenRefine?style=social&color=white)](https://github.com/OpenRefine/OpenRefine/stargazers)  
  Power-user open-source workbench for exploring, cleaning, clustering, reconciling against external registries, and transforming messy reference and master datasets.

- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com/great-expectations/great_expectations)** [![GitHub stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Industry-standard Python data quality framework for automated data validation, profiling, and living data documentation across pipelines.

- **[CKAN (`ckan/ckan`)](https://github.com/ckan/ckan)** [![GitHub stars](https://img.shields.io/github/stars/ckan/ckan?style=social&color=white)](https://github.com/ckan/ckan/stargazers)  
  World's leading open-source enterprise and government data portal platform for cataloging, governing, versioning, and publishing trusted information assets via APIs.

- **[Amundsen (`amundsen-io/amundsen`)](https://github.com/amundsen-io/amundsen)** [![GitHub stars](https://img.shields.io/github/stars/amundsen-io/amundsen?style=social&color=white)](https://github.com/amundsen-io/amundsen/stargazers)  
  Open-source data discovery and metadata engine originally built at Lyft for indexing tables, dashboards, and ownership across enterprise data warehouses.

- **[Unity Catalog (`unitycatalog/unitycatalog`)](https://github.com/unitycatalog/unitycatalog)** [![GitHub stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open, multimodal catalog for data and AI providing unified governance, fine-grained access control, and open APIs across tables, files, and ML models.

- **[Pimcore (`pimcore/pimcore`)](https://github.com/pimcore/pimcore)** [![GitHub stars](https://img.shields.io/github/stars/pimcore/pimcore?style=social&color=white)](https://github.com/pimcore/pimcore/stargazers)  
  Comprehensive open-source Master Data Management (MDM), Product Information Management (PIM), Digital Asset Management (DAM), and Customer Data Platform (CDP) suite.

- **[OpenLineage (`OpenLineage/OpenLineage`)](https://github.com/OpenLineage/OpenLineage)** [![GitHub stars](https://img.shields.io/github/stars/OpenLineage/OpenLineage?style=social&color=white)](https://github.com/OpenLineage/OpenLineage/stargazers)  
  Open standard and instrumentation framework for collecting and analyzing real-time data lineage across Spark, Airflow, dbt, and Flink.

- **[Splink (`moj-analytical-services/splink`)](https://github.com/moj-analytical-services/splink)** [![GitHub stars](https://img.shields.io/github/stars/moj-analytical-services/splink?style=social&color=white)](https://github.com/moj-analytical-services/splink/stargazers)  
  Ultra-fast open-source probabilistic record linkage and deduplication library developed by the UK Ministry of Justice capable of linking 100M+ records across DuckDB, Spark, and PostgreSQL.

- **[Soda Core (`sodadata/soda-core`)](https://github.com/sodadata/soda-core)** [![GitHub stars](https://img.shields.io/github/stars/sodadata/soda-core?style=social&color=white)](https://github.com/sodadata/soda-core/stargazers)  
  Open-source data reliability and quality testing CLI/SDK using human-readable SodaCL checks to detect anomalies, schema drift, and freshness issues.

- **[Marquez (`MarquezProject/marquez`)](https://github.com/MarquezProject/marquez)** [![GitHub stars](https://img.shields.io/github/stars/MarquezProject/marquez?style=social&color=white)](https://github.com/MarquezProject/marquez/stargazers)  
  Reference implementation for OpenLineage providing a metadata repository, lineage graph visualization, and job/dataset execution tracking.

- **[Apache Atlas (`apache/atlas`)](https://github.com/apache/atlas)** [![GitHub stars](https://img.shields.io/github/stars/apache/atlas?style=social&color=white)](https://github.com/apache/atlas/stargazers)  
  Enterprise-grade open-source metadata management and governance framework providing classification-based security tagging, data lineage, and glossary management for big data ecosystems.

- **[Apache Polaris (`apache/polaris`)](https://github.com/apache/polaris)** [![GitHub stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers)  
  Vendor-neutral open-source lakehouse catalog providing unified multi-engine data governance, RBAC permissions, credential vending, and Apache Iceberg REST APIs.

- **[Zingg (`zinggAI/zingg`)](https://github.com/zinggAI/zingg)** [![GitHub stars](https://img.shields.io/github/stars/zinggAI/zingg?style=social&color=white)](https://github.com/zinggAI/zingg/stargazers)  
  Scalable open-source Machine Learning entity resolution and record-linkage engine built on Apache Spark for deduplicating, matching, and building Master Data Management golden records.

- **[Egeria (`odpi/egeria`)](https://github.com/odpi/egeria)** [![GitHub stars](https://img.shields.io/github/stars/odpi/egeria?style=social&color=white)](https://github.com/odpi/egeria/stargazers)  
  LF AI & Data open-source metadata and governance standard providing open APIs and automated connectors to synchronize metadata and glossaries across heterogeneous enterprise catalogs.

- **[Alfresco Community Edition (`Alfresco/alfresco-community-repo`)](https://github.com/Alfresco/alfresco-community-repo)** [![GitHub stars](https://img.shields.io/github/stars/Alfresco/alfresco-community-repo?style=social&color=white)](https://github.com/Alfresco/alfresco-community-repo/stargazers)  
  Enterprise-grade open-source Enterprise Content Management (ECM) platform supporting CMIS standards, versioned repositories, BPM workflows, full-text search, and granular ACLs.

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Information-Management-EIM&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Information-Management-EIM&type=date&legend=top-left)

## 🤝 How to Contribute
Contributions are welcome! Please open a Pull Request to add new Enterprise Information Management (EIM) SaaS platforms or open-source projects, update pricing/metrics, or improve descriptions.

## 💖 Support
Thank you for exploring **Awesome Enterprise Information Management (EIM)**! If you found this repository helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute improvements
- 📢 **Share** it with your team, data governance community, or network
- ☕ **Buy me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

## ⚖️ Disclaimer
Information, pricing, and company metrics are compiled from public sources and vendor documentation for informational purposes only. Verify directly with vendors before making procurement decisions.

