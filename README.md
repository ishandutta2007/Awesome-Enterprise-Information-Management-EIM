# Awesome-Enterprise-Information-Management-EIM

# Top Enterprise Information Management (EIM) Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Active Metadata Catalogs & Data Governance, Master Data Management (MDM), Enterprise Content Management (ECM), Data Quality & Lineage, Data Integration & Privacy Compliance*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Information Management (EIM)**. These platforms govern both structured and unstructured corporate information across its entire lifecycle—uniting Master Data Management (MDM) golden records, active metadata catalogs and column-level lineage, Enterprise Content Management (ECM) and records retention, automated data quality validation, and PII privacy governance.

**Examples** include SAP Enterprise Information Management, Informatica Intelligent Data Management Cloud (IDMC), OpenText Content Cloud, Collibra, Alation, Qlik Talend Cloud, Precisely, Boomi, Ataccama ONE, and IBM InfoSphere (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, active metadata catalogs & lineage engines (OpenMetadata, DataHub, Apache Atlas, OpenLineage/Marquez), Master Data Management & entity resolution tools (Pimcore, Zingg, Splink), Enterprise Content & Document Management Systems (Alfresco Community, Paperless-ngx, Mayan EDMS, Nextcloud Hub), and data quality/privacy suites (Great Expectations, Soda Core, Microsoft Presidio) — ideal for CDOs, information architects, data governance leads, and enterprise engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[SAP Enterprise Information Management (EIM & Datasphere)](https://sap.com)**  
  Enterprise information governance suite uniting SAP Master Data Governance (MDG), SAP Information Steward data quality, Data Services ETL, and SAP Datasphere semantic cataloging.

- **[Informatica Intelligent Data Management Cloud (IDMC)](https://informatica.com)**  
  Comprehensive cloud EIM platform powered by CLAIRE AI offering Master Data Management (MDM), Cloud Data Governance & Catalog, Data Quality, and high-scale Data Integration.

- **[OpenText Content Cloud & Extended ECM](https://opentext.com)**  
  Industry-leading Enterprise Information Management suite governing unstructured content, records lifecycle compliance, digital archiving, and SAP/Salesforce document integration.

- **[Collibra Data Intelligence Platform](https://collibra.com)**  
  Enterprise data governance, active metadata catalog, automated lineage, and data privacy platform providing business glossaries, stewardship workflows, and AI governance policies.

- **[Alation](https://alation.com)**  
  Enterprise data intelligence and active data catalog platform featuring behavioral usage analytics, automated lineage, policy management, and AI-assisted data discovery.

- **[Qlik Talend Cloud (Data Integration & Quality)](https://qlik.com)**  
  Unified EIM platform combining real-time CDC data integration, automated data quality profiling, Talend Trust Score™, and active metadata cataloging.

- **[Precisely (Data Integrity Suite)](https://precisely.com)**  
  Enterprise data integrity platform uniting Master Data Management, data quality, data governance, spatial location intelligence, and curated data enrichment.

- **[Boomi Enterprise Platform](https://boomi.com)**  
  Cloud-native iPaaS and information management suite combining low-code application/data integration, Master Data Hub synchronization, API management, and B2B/EDI workflows.

- **[Ataccama ONE](https://ataccama.com)**  
  AI-powered unified data management platform combining automated data quality, Master Data Management, reference data, data catalog, and lineage in a single fabric.

- **[IBM InfoSphere & IBM Knowledge Catalog](https://ibm.com)**  
  Enterprise information integration, Master Data Management (MDM), InfoSphere DataStage ETL, and active metadata governance platform for hybrid cloud environments.

## Open-Source GitHub Projects

- **[OpenMetadata (`open-metadata/OpenMetadata`)](https://github.com)**  
  Flagship unified open-source metadata repository, data catalog, and governance platform featuring end-to-end column-level lineage, business glossaries, data quality profiling, and RBAC policies.

- **[DataHub (`datahub-project/datahub`)](https://github.com)**  
  Extensible, stream-based open-source metadata platform originally created at LinkedIn for enterprise data discovery, federated governance, impact analysis, and domain ownership.

- **[Apache Atlas (`apache/atlas`)](https://github.com)**  
  Enterprise-grade open-source metadata management and governance framework providing classification-based security tagging, data lineage, and glossary management for big data ecosystems.

- **[Pimcore (`pimcore/pimcore`)](https://github.com)**  
  Comprehensive open-source Master Data Management (MDM), Product Information Management (PIM), Digital Asset Management (DAM), and Customer Data Platform (CDP) suite.

- **[Zingg (`zinggAI/zingg`)](https://github.com)**  
  Scalable open-source Machine Learning entity resolution and record-linkage engine built on Apache Spark for deduplicating, matching, and building Master Data Management golden records.

- **[Splink (`moj-analytical-services/splink`)](https://github.com)**  
  Ultra-fast open-source probabilistic record linkage and deduplication library developed by the UK Ministry of Justice capable of linking 100M+ records across DuckDB, Spark, and PostgreSQL.

- **[Alfresco Community Edition (`Alfresco/alfresco-community-repo`)](https://github.com)**  
  Enterprise-grade open-source Enterprise Content Management (ECM) platform supporting CMIS standards, versioned repositories, BPM workflows, full-text search, and granular ACLs.

- **[Paperless-ngx (`paperless-ngx/paperless-ngx`)](https://github.com)**  
  Leading self-hosted open-source document management system featuring Tesseract OCR, ML-based correspondent/tag classification, immutable archiving, and instant full-text search.

- **[Mayan EDMS (`mayan-edms/Mayan-EDMS`)](https://gitlab.com)**  
  Feature-rich open-source Electronic Document Management System built on Django offering multi-language OCR, document state workflows, cryptographic signature verification, and RBAC.

- **[Nextcloud Hub (`nextcloud/server`)](https://github.com)**  
  Comprehensive self-hosted Enterprise File Sync & Share (EFSS) and content collaboration suite featuring automated retention rules, file access control, and end-to-end encryption.

- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com)**  
  Industry-standard open-source data quality and validation framework enabling data stewards and engineers to codify automated schema, completeness, and statistical expectations.

- **[Soda Core (`sodadata/soda-core`)](https://github.com)**  
  Developer-friendly open-source data quality CLI and Python library using human-readable YAML checks (`SodaCL`) to continuously monitor data reliability across warehouses and lakes.

- **[OpenLineage & Marquez (`MarquezProject/marquez`)](https://github.com)**  
  CNCF open-source metadata standard and lineage server automatically collecting dataset and job provenance from Airflow, Dagster, Spark, dbt, and Flink pipelines.

- **[Airbyte (`airbytehq/airbyte`) & Apache NiFi (`apache/nifi`)](https://github.com)**  
  Leading open-source ELT connector platform (350+ connectors) and visual dataflow automation engine for integrating and mediating structured and unstructured enterprise information.

- **[Apache Hop (`apache/hop`)](https://github.com)**  
  Modern, metadata-driven open-source visual ETL and data orchestration platform (successor to Pentaho Kettle) featuring drag-and-drop pipelines and multi-engine execution.

- **[Microsoft Presidio (`microsoft/presidio`)](https://github.com)**  
  Open-source context-aware PII detection, classification, and anonymization SDK helping information governance teams automatically discover and redact sensitive personal data.

- **[Apache Polaris (`apache/polaris`) & Unity Catalog OSS (`unitycatalog/unitycatalog`)](https://github.com)**  
  Vendor-neutral open-source lakehouse catalogs providing unified multi-engine data governance, RBAC permissions, credential vending, and Iceberg REST APIs.

- **[Egeria (`odpi/egeria`)](https://github.com)**  
  LF AI & Data open-source metadata and governance standard providing open APIs and automated connectors to synchronize metadata and glossaries across heterogeneous enterprise catalogs.

- **[OpenRefine (`OpenRefine/OpenRefine`)](https://github.com)**  
  Power-user open-source workbench for exploring, cleaning, clustering, reconciling against external registries, and transforming messy reference and master datasets.

- **[CKAN (`ckan/ckan`)](https://github.com)**  
  World's leading open-source enterprise and government data portal platform for cataloging, governing, versioning, and publishing trusted information assets via APIs.
