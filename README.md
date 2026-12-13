# Enterprise Audit & Cross-Process Logging Framework for Oracle Integration (OIC)

* **Author:** Subhadeep
* **Created Date:** December 13, 2026
* **Program Milestone:** Oracle ACE Apprentice – Product Usage
* **Oracle Products Used:** Oracle Integration 3 (OIC), Oracle Autonomous Transaction Processing (ATP), OIC Pub/Sub Topics, OIC Embedded File Server

---

## Overview

Oracle Integration 3 (OIC) provides built-in operational observability for real-time troubleshooting, with standard activity stream retention policies typically spanning 3 to 32 days. For enterprises running high-volume, multi-step business orchestrations, operations and compliance teams often require:

1. **Long-Term Retention:** Persisting execution metadata, runtime parameters, and interim payloads beyond OIC's native retention window.
2. **End-to-End Parent–Child Lineage:** Linking parent orchestrations and spawned child integrations into a single queryable hierarchy via `PARENT_INTEGRATION_FLOWID` and `INTEGRATION_FLOW_ID`.
3. **Self-Service Operational Reporting:** Exposing normalized relational tables and views in Oracle Autonomous Transaction Processing (ATP) to power Oracle APEX, BI Publisher, or Oracle Analytics dashboards without hitting OIC Monitoring API rate limits.

This repository provides a decoupled, reusable **Audit & Error Logging Framework** built on OIC 3 and Oracle ATP.

---

## Solution Architecture & Process Flow

The framework separates **telemetry capture** from **database persistence** using an asynchronous, event-driven publish/subscribe pattern so upstream business integrations remain insulated from downstream database latency.

```text
[Parent / Child OIC Business Flow]
       │
       ▼  (1. Canonical Log Payload)
[Common Log Publishing Service]
       │
       ▼  (2. Asynchronous Event)
[Primary OIC Pub/Sub Topic]
       │
       ▼  (3. Event Consumption)
[Common Log Subscription Service] ──► [Common Logging Service]
                                            │
                                            ├──► (4a. Generate Sequence EXECUTION_ID)
                                            ├──► (4b. Insert Tracking & Params ──► OIC_INT_TRACKING_TBL)
                                            ├──► (4c. If Error Data present   ──► OIC_INT_ERROR_TBL)
                                            └──► (4d. If File Data present    ──► OIC_INT_FILE_DETAILS_TBL)
                                                                                        │
                                                                                        ▼
                                                                     [ATP Reporting Views & Dashboard]
```

*(Optional: Once you upload your diagram image to a `diagrams/` folder, uncomment the line below)*
<!-- ![OIC Monitoring Dashboard Architecture](diagrams/oic-logging-architecture.png) -->

### Four-Tier Fault Handling & Telemetry Durability

To prevent telemetry loss during transient connectivity issues or database maintenance windows, the framework enforces a four-tier recovery pipeline:

1. **Tier 1 – Lookup-Driven Retry Loop:** All ATP Adapter `INSERT` operations execute inside a retry loop whose maximum retry count is externalized in `CommonLoggingLookup`, allowing runtime tuning without redeploying code.
2. **Tier 2 – Payload Classification & Multi-Topic Fan-Out:** If retries are exhausted, the **Common Log Publisher on Error Service** inspects the payload and routes applicable segments to specialized recovery topics (`MilestoneData QueueingEvent`, `ErrorData QueueingEvent`, and `FileDetailsData QueueingEvent`).
3. **Tier 3 – Isolated Fault Subscribers:** Dedicated subscriber integrations (`MILEST_LOG_SUBSCR_ON_FAULT`, `ERROR_DETAIL_SUBSCR_ON_FAULT`, `FILE_DETAIL_SUBSCR_ON_FAULT`) independently retry persistence per target table.
4. **Tier 4 – OIC File Server Fallback & Alerting:** If secondary retries also fail, the subscriber serializes the telemetry payload as JSON onto the **OIC Embedded File Server** and sends an automated email notification to operations for later replay.

> **Extensibility Note:** Because the ingestion and recovery layers rely on an event-driven publish/subscribe model, the messaging backbone can also be extended to external streaming brokers such as **OCI Streaming** or **Apache Kafka** depending on enterprise licensing and throughput needs.

---

## Repository Structure

```text
oic-atp-audit-logging-framework/
├── README.md                                  # Architecture overview and setup guide
├── oic/                                       # Sanitized OIC 3 project archive (.car)
└── sql/                                       # Oracle ATP table DDL scripts
```

---

## Database Schema Overview (Oracle ATP)

| Table Name | Role | Key Attributes |
| :--- | :--- | :--- |
| **`OIC_INT_TRACKING_TBL`** | Master milestone & execution log | `EXECUTION_ID` (PK), `INTEGRATION_FLOW_ID`, `PARENT_INTEGRATION_FLOWID`, `PROCESS_NAME`, `EXECUTION_STATUS`, `BUSINESS_IDENTIFIER`, `PROJECT_IDENTIFIER`, `PARAM1..10`, `VALUE1..10`, `PAYLOAD` (`CLOB`) |
| **`OIC_INT_ERROR_TBL`** | Fault & exception details | `ERROR_ID` (Identity), `EXECUTION_ID`, `ERROR_CODE`, `ERROR_MESSAGE`, `ERROR_DETAILS`, `ERROR_TYPE`, `RETRY_COUNT`, `ERROR_OCCURRED_AT_STAGE` |
| **`OIC_INT_FILE_DETAILS_TBL`** | Batch & SFTP file audit log | `FILE_ID` (Identity), `EXECUTION_ID`, `FILE_NAME`, `FILE_PATH`, `FILE_SIZE_BYTES`, `FILE_TYPE`, `ARCHIVE_LOCATION`, `FILE_INFO_CAPTURED_AT_STAGE` |

---

## Setup & Deployment Guide

1. **Provision Database Objects in ATP:**
   * Connect to your Oracle Autonomous Transaction Processing instance via SQL Developer Web or SQLcl.
   * Run the DDL script in the `sql/` folder to create `OIC_INT_TRACKING_TBL`, `OIC_INT_ERROR_TBL`, `OIC_INT_FILE_DETAILS_TBL`, and the execution sequence.
2. **Import the OIC Project:**
   * In Oracle Integration 3, navigate to **Projects** $\rightarrow$ **Import** and upload the sanitized `.car` archive from the `oic/` folder.
3. **Configure Connections & Lookups:**
   * Update credentials for `ATP_DB` (ATP wallet & service name), `OIC_REST`, and `OIC_FILE_SERVER`.
   * Review `CommonLoggingLookup` and `LoggingMilestoneLookup` to set retry thresholds and alert recipient addresses.
4. **Activate & Verify:**
   * Activate the subscriber services first, followed by `Common Logging Service` and `Common Log Publishing Service`.
   * Trigger a parent–child integration flow (e.g., passing `projectNumber`, `TaskNumber`, and `parentIntegrationFlowId`) and query `OIC_INT_TRACKING_TBL and/ or OIC_INT_ERROR_TBL as the case may be,` to verify hierarchical correlation and payload capture.
