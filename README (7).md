# CityPulse – Real-Time Mobility Intelligence & BigQuery Analytics Platform

**HCL Model Hackathon – Day 09 | Team E | 30 December 2026**

CityPulse is a fictional mobility service used to demonstrate an end-to-end data engineering solution on Google Cloud Platform (GCP). The solution combines batch files and real-time events, validates and deduplicates incoming records, builds a layered BigQuery warehouse, reconstructs trip histories, reconciles payments and generates operational analytics. A quality gate prevents inconsistent revenue from being published as trusted data.

> **Implementation status:** This README consolidates the target GCP design, local streaming simulation and synthetic SQL demonstration from the five members' combined report. Member 2's report explicitly states that cloud deployment was not performed because full GCP access was unavailable. Member 4's SQL was prepared and payment results were calculated locally, but BigQuery execution is pending. Member 3 reports warehouse implementation; live job execution is not independently verified here. Integration, production monitoring, dashboard deployment and measured query cost comparisons remain to be confirmed. Illustrative figures must not be presented as live cloud evidence.

## Contents

- [Problem statement](#problem-statement)
- [Objectives](#objectives)
- [Team contributions](#team-contributions)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Project files and data contracts](#project-files-and-data-contracts)
- [Getting started](#getting-started)
- [End-to-end implementation](#end-to-end-implementation)
- [Business analytics and results](#business-analytics-and-results)
- [Data quality and trusted revenue](#data-quality-and-trusted-revenue)
- [Testing and validation](#testing-and-validation)
- [Monitoring, cost and security](#monitoring-cost-and-security)
- [Demonstration and completion checklist](#demonstration-and-completion-checklist)
- [Limitations and future enhancements](#limitations-and-future-enhancements)
- [Appendix: isolated BigQuery demonstration](#appendix-isolated-bigquery-demonstration)
- [Conclusion](#conclusion)

## Problem statement

A mobility service continuously generates booking, driver, vehicle, GPS, payment and incident data. Some records arrive in batch CSV/JSON files while others arrive in streaming messages. Events can be duplicated, delayed, delivered out of order or malformed. Payment records can be missing, duplicated or inconsistent with the trip fare.

Without a reliable processing and warehouse design, these conditions can lead to inflated revenue, incorrect trip statuses, inaccurate demand estimates and misleading operational dashboards. CityPulse addresses these problems through separate ingestion paths, consistent data contracts, event-history reconstruction, quality checks, audit records and controlled publication of trusted analytics.

## Objectives

1. Generate synthetic mobility datasets and organise a secure cloud storage landing area.
2. Ingest batch files and trip, GPS and payment event streams.
3. Validate, deduplicate and process events in five-minute event-time windows.
4. Handle late and out-of-order events without corrupting business results.
5. Develop raw, refined and mart warehouse layers in BigQuery.
6. Use incremental MERGE operations and deterministic trip lifecycle reconstruction.
7. Reconcile expected trip fares with captures and refunds.
8. Produce ten analytical outputs and a data-quality scorecard.
9. Design integration, orchestration, operational monitoring and safe reruns.
10. Demonstrate failure handling, security and cost-aware warehouse queries.

## Team contributions

The student order on the cover page differs from the technical member numbers. The technical roles follow the individual work reports.

| Technical role | Contributor | Responsibilities |
|---|---|---|
| Member 1 – Storage and data generation | Bhuvanesh L* | Cloud Storage, synthetic files, data contracts, validation and quarantine |
| Member 2 – Pub/Sub and streaming processing | S A Tharun | Event producers, topics/subscriptions, validation, deduplication, windowing and offline simulation |
| Member 3 – BigQuery data warehouse | Dharun P | Staging, raw/refined/mart layers, SQL transforms, MERGE, lifecycle and audit |
| Member 4 – Payment reconciliation and analytics | Dharnish V | Payment exceptions, observed/trusted revenue, ten analytics queries, quality gate and dashboard demonstration |
| Member 5 – Integration, testing and monitoring | K H Reethika | Component integration, IAM, execution dependencies, failure tests, monitoring and cost review |

*Member 1's section does not name its contributor. Bhuvanesh L is the remaining Team E member after the other four named reports are matched; confirm this assignment before publication. The student HCL IDs are retained in the supplied cover page rather than repeated in a potentially public README.*

## Architecture

~~~mermaid
flowchart TD
    S[Synthetic mobility data] --> B[Batch CSV and NDJSON files]
    S --> P[Trip, GPS and payment producers]
    B --> G[Cloud Storage raw landing]
    P --> Q[Pub/Sub topics and subscriptions]
    Q --> F[Apache Beam / Dataflow: validate, deduplicate, event-time windows]
    G --> L[BigQuery batch staging and load]
    F --> R[BigQuery raw records]
    L --> R
    F -->|Invalid| X[Quarantine / dead-letter]
    L -->|Invalid| X
    F -->|Beyond lateness allowance| Y[Late-event audit / controlled replay]
    R --> C[Refined: cleaned entities and event history]
    C --> T[Trip lifecycle reconstruction]
    C --> A[Payment canonicalisation and reconciliation]
    T --> M[Analytical marts]
    A --> M
    M --> H{Revenue quality gate}
    H -->|PASS| Z[Trusted revenue and reporting views]
    H -->|BLOCKED| E[Exception review / retain last approved snapshot]
    M --> D[Operational analytics and quality scorecard]
    Z --> D
    O[Integration: orchestration, logging, monitoring and IAM] -.-> F
    O -.-> R
    O -.-> H
~~~

**Design rationale:** Cloud Storage and Pub/Sub accommodate different delivery patterns. Both paths converge in BigQuery after source-specific validation. Raw data preserves traceability; refined tables provide stable validated entities and event history; marts answer business questions. Diagnostic analytics can display exceptions, but approved revenue is released only after the quality gate passes. Member 5 coordinates dependencies and checks across the flow.

## Technology stack

| Technology | Purpose |
|---|---|
| Google Cloud Platform | Integrated target cloud infrastructure |
| Cloud Storage | Batch landing, curated storage and quarantine |
| Pub/Sub | Event-driven message ingestion |
| Apache Beam / Dataflow | Target validation, windowing, deduplication and late-event routing |
| Python | Synthetic data generation, publisher and local simulation |
| BigQuery / GoogleSQL | Warehouse, CTEs, window functions, MERGE, joins, aggregations and analytical views |
| Looker Studio / Data Studio | Proposed dashboards and business visualisation |
| Cloud Logging and Cloud Monitoring | Proposed logs, operational metrics and alerts |
| Workflows / Cloud Scheduler | Optional scheduled execution and orchestration |
| Cloud IAM | Least-privilege user and service-account permissions |

## Project files and data contracts

The primary implementation reference is [DAY-09-FINAL DOCUMENTATION.docx](DAY-09-FINAL%20DOCUMENTATION.docx). Keep it beside this README to use that relative link.

### Suggested repository structure

This proposed organisation describes where the team's code and outputs can be placed; it is not an inventory of files verified to exist in an uploaded repository.

~~~text
citypulse-mobility/
├── README.md
├── DAY-09-FINAL DOCUMENTATION.docx
├── data/
│   ├── trips.csv
│   ├── gps_events.json
│   ├── payments.csv
│   ├── vehicles.csv
│   ├── drivers.csv
│   ├── service_incidents.csv
│   └── stream_events.json
├── ingestion/       # Python generation, upload and batch validation
├── streaming/       # Event producer, Beam design and local simulation
├── warehouse/       # DDL, staging loads, refined MERGE and lifecycle SQL
├── analytics/       # Payment reconciliation, ten queries and quality gate
├── monitoring/      # Workflow, monitoring and failure-test specifications
└── evidence/        # Local outputs and genuine cloud evidence when available
~~~

Member 2's report refers to a separate ZIP containing the Python simulation and generated accepted, duplicate, late, quarantine and summary outputs. The ZIP was not supplied with the merged Word report for this README. Use the actual filenames from that ZIP if available.

### Source datasets

| Source file | Important business fields | Purpose |
|---|---|---|
| trips.csv | trip_id, driver_id, vehicle_id, pickup/drop-off zones, booking/event timestamps, status | Trip bookings and activity |
| gps_events.json | event_id, trip_id, vehicle_id, event_time, latitude, longitude, speed_kmph | GPS location activity |
| payments.csv | payment_id, trip_id, amount, payment_status, payment_time | Payment transactions |
| vehicles.csv | vehicle_id, vehicle_type, capacity, service_zone, active_flag | Vehicle reference |
| drivers.csv | driver_id, driver_type, home_zone, active_flag | Driver reference |
| service_incidents.csv | incident_id, incident_type, severity, zone, reported/resolved time | Service incident information |
| stream_events.json | event_id, event_type, trip_id or payload reference, event_time, publish_time | Synthetic streaming events |

### Shared data contracts and validation

- Use fictional, stable trip, event, vehicle, driver, payment and incident identifiers.
- Store time in UTC. Distinguish event_time (business event occurrence), publish_time (producer send time), and ingestion_timestamp/ingested_at (warehouse arrival).
- Validate required identifiers, mandatory fields, valid JSON and timestamps, GPS latitude between -90 and 90, longitude between -180 and 180, non-negative numeric speed and payment amounts.
- Use a consistent currency and numeric amount type; captures and refunds are represented by positive input amounts and signed only when calculating net amounts.
- Add batch_id, source_file and ingestion metadata when loading raw records. Do not assume the source contains those metadata fields.
- Retain rejected and excessively late records with raw payload or source references and reasons for traceability.

### Integration contract adjustments

The merged reports use slightly different source tables and columns. Agree on one interface or create read-only adapter views before integration.

| Difference | Required action |
|---|---|
| dropoff_zone vs drop_zone; status vs trip_status | Map equivalent names and choose canonical fields. |
| Member 2 suggests trip_events_raw, gps_events_raw, payment_events_raw; Member 3 uses raw trips, gps_events, payments and stream_events | Confirm a single destination for each stream; do not assume the two inventories are identical. |
| event_type versus lifecycle status in payload | Parse the actual event payload; event type is not necessarily the lifecycle state. |
| Member 4 requires expected fare and reconstructed lifecycle timestamps | Provide approved fare and booking/arrival/start/completion fields; do not derive the fare from paid amount. |
| GPS analytics require zone and ingestion time; incidents require opening/resolution times | Enrich the GPS zone and supply actual incident timestamps rather than only resolution status. |
| payment_status vs status, captures/refunds and repeated snapshots | Agree on transaction status mapping, distinct payment/refund IDs and valid state changes versus duplicate deliveries. |
| Audit records across different workstreams | Map one row per batch/run with accepted, rejected, duplicate, late and processing-time fields; distinguish overlapping counters. |

## Getting started

### Prerequisites

- An authorised shared GCP project, approved billing, common region and IAM permissions.
- Google Cloud Console and Python 3.
- Google Cloud CLI (optional for CLI deployment examples).
- Google Cloud Python Pub/Sub client and Apache Beam GCP dependencies if implementing a cloud producer/pipeline.
- BigQuery query access and permission to create the isolated demonstration dataset.

### Common setup

1. Open [Google Cloud Console](https://console.cloud.google.com/) and create/select the shared project with the proposed display name **CityPulse-Mobility**.
2. Record the actual project ID. Do not assume the display name is the project ID.
3. Agree on a region. Member 3 suggested asia-south1 (Mumbai); use the location of the team's actual compatible resources.
4. Enable the required Cloud Storage, Pub/Sub, Dataflow and BigQuery APIs where appropriate.
5. Verify project permissions and billing controls. Use private storage and never publish real passenger, driver or payment data.
6. Share common resource names and schemas before implementing components.

Member 2 includes these illustrative CLI commands. Replace the placeholder and run only with the relevant permissions.

~~~bash
gcloud config set project YOUR_PROJECT_ID
gcloud services enable pubsub.googleapis.com dataflow.googleapis.com bigquery.googleapis.com
~~~

### Execution modes

| Mode | How to run | Evidence |
|---|---|---|
| Offline Python simulation | Run the Member 2 script from the separate simulation package if available. | Real local routing and outcome files |
| Isolated BigQuery analytics demo | Create citypulse_member4_demo and run the appendix SQL sequentially. | Expected synthetic values; actual query evidence once run |
| Integrated cloud deployment | Complete the following stages in the shared project. | Genuine Cloud Storage/Pub/Sub/Dataflow/BigQuery job evidence, dashboard and test results |

A local simulation demonstrates the processing rules but does not establish the reliability or performance of a real Dataflow deployment.

## End-to-end implementation

### Stage 1 — Cloud Storage and data generation (Member 1)

Create a private bucket with the proposed name citypulse-mobility-data. If the name is unavailable, choose a unique team-specific suffix and update references consistently.

~~~text
gs://citypulse-mobility-data/
├── raw/
│   ├── trips/
│   ├── gps/
│   ├── payments/
│   ├── vehicles/
│   ├── drivers/
│   └── incidents/
├── quarantine/
└── curated/
~~~

1. Generate the seven synthetic input files using the agreed schema.
2. Validate file headers, types, mandatory fields, timestamps and numeric ranges. If loading JSON into BigQuery, verify newline-delimited JSON format.
3. Upload input objects to the relevant raw prefix (original raw files should be immutable or versioned).
4. Retain invalid records in quarantine with rejection reason and source reference.
5. Verify row counts, source samples and permissions.
6. Share paths, schema definitions and sample payloads with the other members.

### Stage 2 — Pub/Sub and streaming processing (Member 2)

| Event stream | Topic | Subscription |
|---|---|---|
| Trip status | trip-status-topic | trip-status-sub |
| GPS | gps-events-topic | gps-events-sub |
| Payment | payment-events-topic | payment-events-sub |

The deployment design uses these resource-creation commands:

~~~bash
gcloud pubsub topics create trip-status-topic
gcloud pubsub topics create gps-events-topic
gcloud pubsub topics create payment-events-topic

gcloud pubsub subscriptions create trip-status-sub --topic=trip-status-topic
gcloud pubsub subscriptions create gps-events-sub --topic=gps-events-topic
gcloud pubsub subscriptions create payment-events-sub --topic=payment-events-topic
~~~

Example synthetic trip-status message:

~~~json
{
  "event_id": "EVT001",
  "event_type": "TRIP_STATUS",
  "trip_id": "TRIP1001",
  "status": "STARTED",
  "event_time": "2026-12-30T10:00:10Z",
  "publish_time": "2026-12-30T10:00:12Z"
}
~~~

GPS messages additionally contain vehicle ID, coordinates and speed. Payment messages contain payment ID, amount and payment status.

#### Streaming processing flow

~~~text
Read messages from matching subscriptions
   -> parse JSON and identify source topic
   -> validate required fields and business values
   -> quarantine invalid messages with rejection reasons
   -> deduplicate using (topic, event_id)
   -> assign business event_time
   -> group in five-minute event-time windows
   -> retain permitted out-of-order events
   -> route events beyond allowed lateness separately
   -> write accepted events to agreed raw BigQuery targets
   -> produce routing and processing metrics
~~~

The offline simulation uses an in-memory set and a maximum-seen-event-time proxy with a five-minute lateness allowance. In production, use Beam's real source watermark and window/lateness semantics, durable deduplication state or idempotent downstream writes, and defined state retention. The analytical five-minute bucket is not itself the allowed-lateness policy.

### Stage 3 — BigQuery warehouse (Member 3)

#### 3.1 Warehouse layers

| Dataset | Responsibility |
|---|---|
| citypulse_raw | Staging and source-aligned records with ingestion metadata |
| citypulse_refined | Validated, standardised, deduplicated entities and event history |
| citypulse_mart | Analytical outputs, reconciliation, trusted revenue and reporting views |

Create or verify the three datasets in the team's approved region and confirm permissions. Keep audit and rejected records separate.

#### 3.2 Staging inventory and ingestion

| File | Staging table | Raw table name proposed by Member 3 |
|---|---|---|
| trips.csv | stg_trips | trips |
| gps_events.json | stg_gps_events | gps_events |
| payments.csv | stg_payments | payments |
| vehicles.csv | stg_vehicles | vehicles |
| drivers.csv | stg_drivers | drivers |
| service_incidents.csv | stg_service_incidents | service_incidents |
| stream_events.json | stg_stream_events | stream_events |

Open BigQuery Studio and create staging tables from the agreed Cloud Storage objects. Set the correct CSV or newline-delimited JSON format, skip CSV header rows where appropriate, inspect schema/types, and compare source row counts with staging counts. Transfer validated records with source_file, batch_id and ingestion_timestamp. Protect replays with a batch ledger or idempotent merge.

Example row-count check (replace the project placeholder):

~~~sql
SELECT 'trips' AS source_name, COUNT(*) AS row_count
FROM `YOUR_PROJECT_ID.citypulse_raw.stg_trips`
UNION ALL
SELECT 'gps_events', COUNT(*)
FROM `YOUR_PROJECT_ID.citypulse_raw.stg_gps_events`
UNION ALL
SELECT 'payments', COUNT(*)
FROM `YOUR_PROJECT_ID.citypulse_raw.stg_payments`;
~~~

#### 3.3 Transformation and idempotent processing

Prepare refined_trips, refined_gps_events, refined_payments, refined_vehicles, refined_drivers, refined_service_incidents, refined_stream_events and trip_event_history. The latest trip snapshot has one row per trip; event history retains one row per canonical event, not one row per trip. Preserve invalid records in rejected_records or rejected_events.

Example event-level deduplication from the report:

~~~sql
SELECT *
FROM `YOUR_PROJECT_ID.citypulse_raw.stream_events`
QUALIFY ROW_NUMBER() OVER (
  PARTITION BY event_id
  ORDER BY event_time DESC, publish_time DESC
) = 1;
~~~

This assumes globally unique event IDs. If the contract defines event IDs only within a topic, use (topic, event_id). Add a stable producer sequence, source offset or ingestion identifier to resolve equal timestamps. Use MERGE for incremental upserts: match history by canonical event key and current snapshots by trip_id. Deduplicate the MERGE source to its intended grain before writing.

#### 3.4 Trip lifecycle reconstruction

~~~text
BOOKED -> DRIVER_ASSIGNED -> ARRIVED -> STARTED -> COMPLETED
    Earlier permitted lifecycle stages may transition to CANCELLED.
~~~

1. Parse trip_id, true lifecycle status, event_time and sequence from the event payload.
2. Preserve each distinct event in the history.
3. Order by event time and deterministic tie-breakers rather than arrival order.
4. Validate permissible transitions and audit impossible sequences.
5. Reconstruct the latest valid trip state and timestamps of each stage.
6. Recompute affected trips when a valid late event arrives.
7. Calculate pickup waiting time, trip duration and cancellation stage from validated intervals.

Illustrative metric expressions after lifecycle timestamps are created:

~~~sql
TIMESTAMP_DIFF(arrived_time, booking_time, MINUTE) AS pickup_wait_minutes,
TIMESTAMP_DIFF(completion_time, start_time, MINUTE) AS trip_duration_minutes
~~~

Partition sufficiently large tables by an appropriate date and cluster on frequently filtered/joined identifiers. Measure actual query bytes scanned before claiming performance improvement.

### Stage 4 — Payment reconciliation and analytics (Member 4)

1. Map refined records to the analytics input contract.
2. Canonicalise payment transactions/snapshots using ROW_NUMBER and deterministic ordering by ingestion time/event ID.
3. Identify duplicate payment IDs and preserve the corresponding exceptions.
4. Identify orphan payments whose trip ID is absent from the trip reference.
5. Calculate net payment as captures minus refunds for each known trip.
6. Left join payments to completed trips so missing payments are not lost.
7. Compare the calculated net payment with the approved expected fare.
8. Produce the ten business analytics queries and a pipeline scorecard.
9. Publish trusted revenue only when critical reconciliation/data-quality checks pass.

| Reconciliation result | Meaning |
|---|---|
| PAID | Net payment equals expected fare |
| UNPAID | Zero net payment against a positive fare |
| PARTIAL | Positive net payment less than expected fare |
| OVERPAID | Net payment exceeds expected fare |
| NEGATIVE_NET | Refunds exceed captures |
| DUPLICATE | Repeated payment transaction snapshot/event requiring audit |
| ORPHAN | Payment references an unknown trip ID |

Diagnostic observed revenue is grouped by payment date and zone, excludes orphan transactions and avoids replay inflation. Use the complete isolated SQL demo in the appendix to reproduce the sample logic and outputs.

### Stage 5 — Integration, testing and monitoring (Member 5)

1. Collect resource names, owners, inputs, outputs, schemas and permissions.
2. Verify batch and streaming hand-offs to the raw layer.
3. Check load counts, validation and rejected-record traceability.
4. Run refined transformations and trip lifecycle reconstruction.
5. Prepare operational marts and payment reconciliation.
6. Evaluate critical checks and block trusted revenue refresh when required.
7. Review jobs, logs, backlog, freshness, exceptions and query cost.
8. Rerun failed stages using stable keys and recorded batch IDs.
9. Recheck quality and record genuine evidence before treating the release as successful.

Cloud Workflows or Cloud Scheduler may coordinate the stages where configured. Treat this as target orchestration until actual cloud workflow executions are recorded.

## Business analytics and results

| No. | Output | Business calculation |
|---:|---|---|
| 1 | Zone demand | Bookings grouped by zone and five-minute event-time interval |
| 2 | Pickup wait and trip duration | Arrival − booking; completion − start |
| 3 | Vehicle utilisation | Occupied time / available time by vehicle type and zone |
| 4 | Cancellation rate | Cancelled trips / eligible bookings by zone and stage |
| 5 | Driver activity | Assigned, completed and cancelled trips by driver |
| 6 | Net revenue | Linked unique captures less refunds by payment date and zone |
| 7 | GPS freshness and arrival delay | Latest event age, ingestion lag and delay bands |
| 8 | Incident analytics | Severity, open incidents and average resolved duration |
| 9 | Demand–supply comparison | Bookings versus contemporaneous active/available vehicles |
| 10 | Data-quality scorecard | Accepted, rejected, duplicate, late, reconciliation and freshness counts |

### Synthetic reconciliation results

The Member 4 fixture contains six bookings from 10:00–11:00 UTC on 30 December 2026, five completed trips, one cancellation and seven payment rows representing six unique payment IDs. P01 is replayed and P07 is an orphan referencing T999. The payment results below were locally calculated independently of BigQuery.

| Trip | Fare (INR) | Net paid (INR) | Difference (INR) | Result |
|---|---:|---:|---:|---|
| T001 | 500 | 500 | 0 | PAID |
| T002 | 700 | 400 | -300 | PARTIAL |
| T003 | 300 | 0 | -300 | UNPAID |
| T004 | 600 | 800 | +200 | OVERPAID |
| T005 | 400 | 400 | 0 | PAID |
| **Total** | **2,500** | **2,100** | **-400** | **3 mismatches** |

Expected additional analytics:

- Exact reconciliations: 2; partial, unpaid and overpaid: 1 each.
- Observed net: North INR 1,300; South INR 800.
- Average pickup wait: 3 minutes in both zones. Average trip duration: 19.33 minutes in North and 16.50 in South.
- GPS: North has two events, one late; South has two events, none late.
- Do not treat INR 2,100 as approved revenue while the gate is blocked.

Vehicle utilisation uses a fixed active-vehicle snapshot for a one-hour demo. Real utilisation must account for actual availability, location and unioned overlapping occupied intervals. Demand minus active supply is a proxy, not proven unmet demand. Open incidents have NULL resolution time, not zero.

## Data quality and trusted revenue

The proposed demo gate requires at least one audit batch, zero rejected records, zero duplicate delivery events, zero duplicate payment IDs, zero orphan payments, zero mismatched completed trips and processing freshness between 0 and 5 minutes. Late arrivals are monitored; unresolved critical lateness should be reviewed under the team's business policy. These are conservative demo thresholds, not production SLAs.

~~~mermaid
flowchart LR
    A[Validated warehouse records] --> B[Payment reconciliation and quality scorecard]
    B --> C{Critical checks pass?}
    C -->|Yes| D[Refresh trusted revenue]
    C -->|No| E[BLOCKED: log exceptions]
    E --> F[Investigate and correct authorised data]
    F --> B
~~~

| Quality scorecard | Expected failing fixture |
|---|---:|
| Accepted / rejected records (fixture telemetry) | 20 / 1 |
| Duplicate / late events (fixture telemetry) | 1 / 1 |
| Duplicate payment IDs / orphan payments | 1 / 1 |
| Reconciled / mismatched completed trips | 2 / 3 |
| Pipeline freshness | 2 minutes |
| Gate | BLOCKED |
| Trusted revenue rows | 0 |

The audit telemetry above is illustrative fixture data, not the actual Member 2 streaming simulation count. In production, evaluate the current reporting release window and unresolved exceptions rather than permanently counting already resolved historical errors.

### Dashboard design

Use BigQuery views as inputs for a Looker Studio/Data Studio report if access is available. Recommended visuals:

- Bookings, completed/cancelled trips and reconciled/mismatched scorecards.
- Zone demand trend by five-minute window.
- Waiting-time/trip-duration, driver activity and vehicle-utilisation charts.
- Payment reconciliation exceptions and observed net by day and zone, explicitly marked diagnostic.
- GPS freshness, incident resolution, rejected/duplicate/late metrics and gate status.
- Trusted revenue sourced only from trusted_revenue. Display a clear blocked/no-approved-data state when the gate fails.

## Testing and validation

### Observed offline streaming simulation

Member 2 reported these results from the executed local Python simulation, not from a GCP job.

| Routing/outcome | Count |
|---|---:|
| Messages received | 8 |
| Accepted unique events within allowance | 4 |
| Replay duplicate suppressed | 1 |
| Late event routed separately | 1 |
| Invalid messages quarantined | 2 |
| Accepted out-of-order event (subset of accepted) | 1 |

### End-to-end test strategy

| Scenario | Injection | Expected result |
|---|---|---|
| Duplicate replay | Repeat the same event/batch three times | Canonical keys stay unique; revenue/counts do not inflate |
| Out-of-order event | Deliver an older trip state after a newer state | Correct valid latest state from event-time ordering |
| Late GPS | Send event beyond lateness allowance | Flag or backfill under controlled policy with audit |
| Poison message | Invalid JSON, coordinates or required fields | Quarantine with reason; valid records continue |
| Partial warehouse load | Interrupt after refined update before mart refresh | Safe rerun; no duplicate or partially trusted rows |
| Payment mismatch | Duplicate, orphan, missing or wrong amount | Detect exception, block trusted revenue when critical |
| Quality gate recovery | Resolve synthetic exceptions and refresh clean audit | Gate PASS, all completed trips reconciled and trusted rows exposed |

The six failure scenarios form the planned integrated test suite; the local streaming results above establish only the executed subset. The Member 4 recovery example predicts five reconciled trips and INR 2,500 trusted net revenue (North 1,600; South 900), not a recorded live cloud outcome.

## Monitoring, cost and security

### Operational checks

| Metric/check | Purpose |
|---|---|
| Pub/Sub backlog and message age | Detect stalled/slow consumption |
| Dataflow job status, processing delay and failure metrics | Detect errors and streaming lag |
| Accepted, rejected, duplicate and late counts | Audit event routing and data quality |
| BigQuery load, transformation and MERGE job status | Prevent dependent stages from treating failed input as successful |
| Row counts and duplicate canonical keys | Check loading and replay behaviour |
| Table freshness, reconciliation exceptions and gate status | Validate reporting readiness |
| Dashboard refresh | Avoid stale or misleading reporting |

Cloud Logging and Cloud Monitoring are proposed for operational visibility. Define alert thresholds with the team and collect evidence before claiming monitoring is deployed.

### Cost and performance optimisation

- Partition sufficiently large fact/event tables using event or business dates.
- Cluster on frequently filtered or joined identifiers such as trip_id and vehicle_id.
- Use partition filters, select needed columns and control bytes billed.
- Compare bytes processed for equivalent unfiltered and partition-filtered queries using actual job results or a dry run.
- Record actual timing and cost figures; no measured cost saving is claimed here.

### Security and IAM

| Identity | Intended access |
|---|---|
| Batch data uploader | Approved storage prefixes only |
| Event publisher | Pub/Sub Publisher on agreed topics |
| Dataflow worker | Pub/Sub Subscriber, Dataflow Worker and approved warehouse/quarantine write access |
| Warehouse engineer | Scoped BigQuery loading/transformation permissions |
| Analytics engineer | BigQuery Job User, read refined data, write only to approved analytics/demo datasets |
| Integration administrator | Authorised resource, workflow, IAM and monitoring management |

Use private buckets, least privilege and designated service accounts. Keep keys, tokens, customer information and real payment/driver details out of the repository.

## Demonstration and completion checklist

### Recommended demo sequence

1. Explain the CityPulse problem and end-to-end architecture.
2. Show storage layout and synthetic source contracts.
3. Demonstrate the actual local streaming simulation outputs.
4. Describe the BigQuery warehouse and event-time lifecycle.
5. Run the isolated SQL demo; explain reconciliation and all ten analytical outputs.
6. Show the blocked gate and optional synthetic recovery logic.
7. Explain testing, monitoring, security and cost optimisation.
8. Show actual cloud evidence only where it has been collected.

### Documented completion status

| Deliverable | Status |
|---|---|
| Storage design, source data contracts and validation rules | Documented; live bucket/object verification pending |
| Stream producer/processor design, duplicate and late-event logic | Documented; local simulation executed; cloud deployment pending |
| BigQuery raw/refined/mart architecture, SQL and MERGE | Documented; Member 3 reports implementation; verify live job evidence |
| Reconciliation and ten analytics queries | SQL prepared; local payment results calculated; live BigQuery execution pending |
| Quality gate and dashboard illustrations | Included; live dashboard pending |
| Integration, monitoring and failure-test plan | Documented; shared-cloud execution evidence pending |
| Query cost comparison | Method documented; measured results pending |

Before reporting final cloud completion, verify project ID/region, all schemas, genuine cloud execution evidence, integrated failure tests, and the quality gate.

## Limitations and future enhancements

- Complete real Pub/Sub/Dataflow deployment and validate actual Beam watermarks, retry behaviour and state retention.
- Add a stable batch ledger and checkpoint-aware mart publication.
- Align source contracts and define schema evolution/compatibility checks.
- Collect time-based availability and zone history for more accurate vehicle utilisation.
- Define currency/rounding, transaction/refund and late-payment rules.
- Define current release-window quality thresholds and monitored exception recovery.
- Automate DQ checks, operational alerts, test execution and infrastructure setup.
- Obtain measured query-cost and performance evidence at representative volume.

## Appendix: isolated BigQuery demonstration

The following blocks are the Member 4 GoogleSQL from the merged report. They provide a self-contained analytics demonstration, not a replacement for all five components.

**Run order:** Create a new dataset named citypulse_member4_demo in an authorised GCP project and the agreed region. Select GoogleSQL in BigQuery Studio. Run the blocks in order, checking outputs after each. CREATE OR REPLACE statements reset isolated demo objects; never point them at a production dataset. The reference timestamp is fixed for reproducibility. Actual live execution has not been verified for this README.

### A1. Create synthetic trips

~~~sql
CREATE OR REPLACE TABLE citypulse_member4_demo.trips AS
SELECT trip_id, zone, driver_id, vehicle_id, status, fare,
  TIMESTAMP_ADD(base, INTERVAL b MINUTE) AS booked_at,
  TIMESTAMP_ADD(base, INTERVAL a MINUTE) AS arrived_at,
  TIMESTAMP_ADD(base, INTERVAL s MINUTE) AS started_at,
  TIMESTAMP_ADD(base, INTERVAL c MINUTE) AS completed_at,
  cancel_stage
FROM UNNEST(ARRAY<STRUCT<trip_id STRING, zone STRING, driver_id STRING,
  vehicle_id STRING, status STRING, fare NUMERIC, b INT64, a INT64,
  s INT64, c INT64, cancel_stage STRING>>[
  ('T001','North','D01','V01','COMPLETED',500,0,2,4,20,''),
  ('T002','North','D02','V02','COMPLETED',700,3,7,8,30,''),
  ('T003','South','D03','V03','COMPLETED',300,7,10,12,25,''),
  ('T004','South','D03','V03','COMPLETED',600,24,27,28,48,''),
  ('T005','North','D01','V01','COMPLETED',400,27,30,31,51,''),
  ('T006','South','D04','V04','CANCELLED',0,28,NULL,NULL,NULL,
   'DRIVER_ASSIGNED')
]) CROSS JOIN (SELECT TIMESTAMP '2026-12-30 10:00:00+00' AS base);
~~~

### A2. Create synthetic payments

~~~sql
CREATE OR REPLACE TABLE citypulse_member4_demo.payments AS
SELECT payment_id, trip_id, status, amount,
  TIMESTAMP_ADD(base, INTERVAL p MINUTE) AS payment_time,
  TIMESTAMP_ADD(base, INTERVAL i MINUTE) AS ingested_at, event_id
FROM UNNEST(ARRAY<STRUCT<payment_id STRING, trip_id STRING,
  status STRING, amount NUMERIC, p INT64, i INT64, event_id STRING>>[
  ('P01','T001','CAPTURED',500,21,22,'E01'),
  ('P01','T001','CAPTURED',500,21,23,'E02'),
  ('P02','T002','CAPTURED',400,31,32,'E03'),
  ('P04','T004','CAPTURED',800,49,50,'E04'),
  ('P05','T005','CAPTURED',500,52,53,'E05'),
  ('P06','T005','REFUNDED',100,55,56,'E06'),
  ('P07','T999','CAPTURED',200,57,58,'E07')
]) CROSS JOIN (SELECT TIMESTAMP '2026-12-30 10:00:00+00' AS base);
~~~

### A3. Create vehicle reference data

~~~sql
CREATE OR REPLACE TABLE citypulse_member4_demo.vehicles AS
SELECT * FROM UNNEST(ARRAY<STRUCT<vehicle_id STRING,
  vehicle_type STRING, zone STRING, is_active BOOL>>[
  ('V01','Car','North',TRUE), ('V02','Bike','North',TRUE),
  ('V03','Car','South',TRUE), ('V04','Bike','South',TRUE)
]);
~~~

### A4. Create GPS and incident inputs

~~~sql
CREATE OR REPLACE TABLE citypulse_member4_demo.gps AS
SELECT event_id, vehicle_id, zone,
  TIMESTAMP_ADD(base, INTERVAL e MINUTE) AS event_time,
  TIMESTAMP_ADD(base, INTERVAL i MINUTE) AS ingested_at
FROM UNNEST(ARRAY<STRUCT<event_id STRING, vehicle_id STRING,
  zone STRING, e INT64, i INT64>>[
  ('G01','V01','North',58,59), ('G02','V02','North',50,58),
  ('G03','V03','South',55,56), ('G04','V04','South',40,41)
]) CROSS JOIN (SELECT TIMESTAMP '2026-12-30 10:00:00+00' AS base);

CREATE OR REPLACE TABLE citypulse_member4_demo.incidents AS
SELECT incident_id, zone, severity,
  TIMESTAMP_ADD(base, INTERVAL o MINUTE) AS opened_at,
  TIMESTAMP_ADD(base, INTERVAL r MINUTE) AS resolved_at
FROM UNNEST(ARRAY<STRUCT<incident_id STRING, zone STRING,
  severity STRING, o INT64, r INT64>>[
  ('I01','North','HIGH',8,28), ('I02','South','MEDIUM',30,50),
  ('I03','South','HIGH',45,NULL)
]) CROSS JOIN (SELECT TIMESTAMP '2026-12-30 10:00:00+00' AS base);
~~~

### A5. Create synthetic audit telemetry

~~~sql
CREATE OR REPLACE TABLE citypulse_member4_demo.audit AS
SELECT 'B01' AS batch_id, 20 AS accepted, 1 AS rejected,
  1 AS duplicates, 1 AS late,
  TIMESTAMP '2026-12-30 10:58:00+00' AS processed_at;
~~~

### A6. Create canonical payments view

~~~sql
CREATE OR REPLACE VIEW citypulse_member4_demo.canonical_payments AS
SELECT * FROM citypulse_member4_demo.payments
QUALIFY ROW_NUMBER() OVER (
  PARTITION BY payment_id
  ORDER BY ingested_at DESC, event_id DESC) = 1;
~~~

### A7. Inspect duplicate and orphan payments

~~~sql
SELECT payment_id, COUNT(*) AS records,
       COUNT(*) - 1 AS extra_records
FROM citypulse_member4_demo.payments
GROUP BY payment_id HAVING COUNT(*) > 1;

SELECT p.payment_id, p.trip_id, p.amount
FROM citypulse_member4_demo.canonical_payments p
LEFT JOIN citypulse_member4_demo.trips t USING (trip_id)
WHERE t.trip_id IS NULL;
~~~

### A8. Create payment reconciliation view

~~~sql
CREATE OR REPLACE VIEW citypulse_member4_demo.reconciliation AS
WITH net AS (
  SELECT trip_id, SUM(CASE status
    WHEN 'CAPTURED' THEN amount
    WHEN 'REFUNDED' THEN -amount ELSE 0 END) AS paid
  FROM citypulse_member4_demo.canonical_payments
  GROUP BY trip_id
), matched AS (
  SELECT t.trip_id, t.zone, t.fare,
         COALESCE(n.paid,0) AS net_paid
  FROM citypulse_member4_demo.trips t
  LEFT JOIN net n USING (trip_id)
  WHERE t.status = 'COMPLETED'
)
SELECT *, net_paid-fare AS difference,
  CASE WHEN net_paid < 0 THEN 'NEGATIVE_NET'
       WHEN net_paid = fare THEN 'PAID'
       WHEN net_paid = 0 THEN 'UNPAID'
       WHEN net_paid < fare THEN 'PARTIAL'
       ELSE 'OVERPAID' END AS result
FROM matched;

SELECT * FROM citypulse_member4_demo.reconciliation
ORDER BY trip_id;
~~~

### A9. Query 1 – booking demand

~~~sql
SELECT zone,
  TIMESTAMP_SECONDS(DIV(UNIX_SECONDS(booked_at),300)*300)
    AS window_start,
  COUNT(*) AS bookings
FROM citypulse_member4_demo.trips
GROUP BY zone, window_start
ORDER BY window_start, zone;
~~~

### A10. Query 2 – pickup waiting time and trip duration

~~~sql
SELECT zone,
  ROUND(AVG(TIMESTAMP_DIFF(arrived_at,booked_at,SECOND))/60,2)
    AS avg_pickup_wait_min,
  ROUND(AVG(TIMESTAMP_DIFF(completed_at,started_at,SECOND))/60,2)
    AS avg_trip_duration_min
FROM citypulse_member4_demo.trips
WHERE status='COMPLETED'
  AND arrived_at >= booked_at AND completed_at >= started_at
GROUP BY zone ORDER BY zone;
~~~

### A11. Query 3 – vehicle utilisation

~~~sql
WITH w AS (
  SELECT TIMESTAMP '2026-12-30 10:00:00+00' AS lo,
         TIMESTAMP '2026-12-30 11:00:00+00' AS hi
), busy AS (
  SELECT vehicle_id,
    SUM(TIMESTAMP_DIFF(LEAST(completed_at,hi),
                       GREATEST(started_at,lo),SECOND)) AS seconds
  FROM citypulse_member4_demo.trips CROSS JOIN w
  WHERE status='COMPLETED' AND completed_at>started_at
    AND started_at<hi AND completed_at>lo
  GROUP BY vehicle_id
)
SELECT v.zone, v.vehicle_type, COUNT(*) AS active_vehicles,
  ROUND(100*SAFE_DIVIDE(SUM(COALESCE(b.seconds,0)),
                        COUNT(*)*3600),2) AS utilisation_pct
FROM citypulse_member4_demo.vehicles v
LEFT JOIN busy b USING (vehicle_id)
WHERE is_active
GROUP BY v.zone,v.vehicle_type;
~~~

### A12. Query 4 – cancellation rate

~~~sql
WITH totals AS (
  SELECT zone, COUNT(*) AS bookings
  FROM citypulse_member4_demo.trips GROUP BY zone
)
SELECT t.zone, t.cancel_stage, COUNT(*) AS cancelled,
  ROUND(100*SAFE_DIVIDE(COUNT(*),MAX(z.bookings)),2) AS rate_pct
FROM citypulse_member4_demo.trips t
JOIN totals z USING (zone)
WHERE t.status='CANCELLED'
GROUP BY t.zone,t.cancel_stage;
~~~

### A13. Query 5 – driver activity

~~~sql
SELECT driver_id, COUNT(*) AS assigned_trips,
  COUNTIF(status='COMPLETED') AS completed_trips,
  COUNTIF(status='CANCELLED') AS cancelled_trips
FROM citypulse_member4_demo.trips
WHERE driver_id IS NOT NULL
GROUP BY driver_id ORDER BY completed_trips DESC,driver_id;
~~~

### A14. Query 6 – observed net revenue

~~~sql
CREATE OR REPLACE VIEW citypulse_member4_demo.revenue_observed AS
SELECT DATE(p.payment_time,'UTC') AS payment_date, t.zone,
  SUM(IF(p.status='CAPTURED',p.amount,0)) AS captured,
  SUM(IF(p.status='REFUNDED',p.amount,0)) AS refunds,
  SUM(CASE p.status WHEN 'CAPTURED' THEN p.amount
                    WHEN 'REFUNDED' THEN -p.amount
                    ELSE 0 END) AS observed_net
FROM citypulse_member4_demo.canonical_payments p
JOIN citypulse_member4_demo.trips t USING(trip_id)
WHERE p.status IN ('CAPTURED','REFUNDED')
GROUP BY payment_date,t.zone;

SELECT * FROM citypulse_member4_demo.revenue_observed
ORDER BY payment_date,zone;
~~~

### A15. Query 7 – GPS freshness and delay distribution

~~~sql
SELECT zone, COUNT(*) AS gps_events,
  COUNTIF(TIMESTAMP_DIFF(ingested_at,event_time,SECOND)>300)
    AS late_events,
  COUNTIF(TIMESTAMP_DIFF(ingested_at,event_time,SECOND)<=300) AS delay_0_5,
  COUNTIF(TIMESTAMP_DIFF(ingested_at,event_time,SECOND) BETWEEN 301 AND 900)
    AS delay_5_15,
  COUNTIF(TIMESTAMP_DIFF(ingested_at,event_time,SECOND)>900) AS delay_over_15,
  ROUND(AVG(TIMESTAMP_DIFF(ingested_at,event_time,SECOND))/60,2)
    AS avg_delay_min,
  TIMESTAMP_DIFF(TIMESTAMP '2026-12-30 11:00:00+00',
    MAX(event_time),MINUTE) AS freshness_min
FROM citypulse_member4_demo.gps
WHERE ingested_at>=event_time
GROUP BY zone ORDER BY zone;
~~~

### A16. Query 8 – incident analysis

~~~sql
SELECT zone,severity,COUNT(*) AS incidents,
  COUNTIF(resolved_at IS NULL) AS open_incidents,
  ROUND(AVG(IF(resolved_at>=opened_at,
      TIMESTAMP_DIFF(resolved_at,opened_at,SECOND)/60,NULL)),2)
    AS avg_resolution_min
FROM citypulse_member4_demo.incidents
GROUP BY zone,severity ORDER BY zone,severity;
~~~

### A17. Query 9 – demand versus active supply

~~~sql
WITH demand AS (
  SELECT zone,
    TIMESTAMP_SECONDS(DIV(UNIX_SECONDS(booked_at),300)*300)
      AS window_start, COUNT(*) AS bookings
  FROM citypulse_member4_demo.trips GROUP BY zone,window_start
), supply AS (
  SELECT zone,COUNT(*) AS active_vehicles
  FROM citypulse_member4_demo.vehicles
  WHERE is_active GROUP BY zone
)
SELECT d.*,COALESCE(s.active_vehicles,0) AS active_vehicles,
  bookings-COALESCE(s.active_vehicles,0) AS demand_gap
FROM demand d LEFT JOIN supply s USING(zone)
ORDER BY window_start,zone;
~~~

### A18. Query 10 – data-quality scorecard

~~~sql
CREATE OR REPLACE VIEW citypulse_member4_demo.quality_scorecard AS
SELECT
  (SELECT COUNT(*) FROM citypulse_member4_demo.audit) AS batches,
  (SELECT COALESCE(SUM(accepted),0) FROM citypulse_member4_demo.audit)
    AS accepted,
  (SELECT COALESCE(SUM(rejected),0) FROM citypulse_member4_demo.audit)
    AS rejected,
  (SELECT COALESCE(SUM(duplicates),0) FROM citypulse_member4_demo.audit)
    AS duplicate_events,
  (SELECT COALESCE(SUM(late),0) FROM citypulse_member4_demo.audit)
    AS late_events,
  (SELECT COUNT(*) FROM (
    SELECT payment_id FROM citypulse_member4_demo.payments
    GROUP BY payment_id HAVING COUNT(*)>1)) AS duplicate_payment_ids,
  (SELECT COUNT(*) FROM citypulse_member4_demo.canonical_payments p
    LEFT JOIN citypulse_member4_demo.trips t USING(trip_id)
    WHERE t.trip_id IS NULL) AS orphan_payments,
  (SELECT COUNTIF(result='PAID')
    FROM citypulse_member4_demo.reconciliation) AS reconciled_trips,
  (SELECT COUNTIF(result!='PAID')
    FROM citypulse_member4_demo.reconciliation) AS mismatched_trips,
  (SELECT TIMESTAMP_DIFF(TIMESTAMP '2026-12-30 11:00:00+00',
     MAX(processed_at),MINUTE) FROM citypulse_member4_demo.audit)
     AS freshness_min;
~~~

### A19. Quality gate and trusted revenue

~~~sql
CREATE OR REPLACE VIEW citypulse_member4_demo.quality_gate AS
SELECT *,
  IF(batches>0 AND rejected=0 AND duplicate_events=0
    AND duplicate_payment_ids=0 AND orphan_payments=0
    AND mismatched_trips=0 AND freshness_min BETWEEN 0 AND 5,
    'PASS','BLOCKED') AS gate_status
FROM citypulse_member4_demo.quality_scorecard;

CREATE OR REPLACE VIEW citypulse_member4_demo.trusted_revenue AS
SELECT r.* FROM citypulse_member4_demo.revenue_observed r
CROSS JOIN citypulse_member4_demo.quality_gate g
WHERE g.gate_status='PASS';

SELECT * FROM citypulse_member4_demo.quality_gate;
SELECT * FROM citypulse_member4_demo.trusted_revenue;
~~~

Expected initial gate: BLOCKED with zero trusted revenue rows. Compare the results with the reconciliation and scorecard tables above.

### A20. Optional synthetic recovery test

**Demo only:** Run this block solely on citypulse_member4_demo after preserving the failing results. It changes fictional payment amounts and simulated audit telemetry to demonstrate gate recovery. Never use this test on real financial records or falsify actual audit data.

~~~sql
DELETE FROM citypulse_member4_demo.payments
WHERE event_id='E01' OR payment_id='P07';

UPDATE citypulse_member4_demo.payments
SET amount=700 WHERE payment_id='P02';

UPDATE citypulse_member4_demo.payments
SET amount=600 WHERE payment_id='P04';

INSERT INTO citypulse_member4_demo.payments
(payment_id,trip_id,status,amount,payment_time,ingested_at,event_id)
VALUES ('P03','T003','CAPTURED',300,
  TIMESTAMP '2026-12-30 10:58:00+00',
  TIMESTAMP '2026-12-30 10:59:00+00','E08');

UPDATE citypulse_member4_demo.audit
SET rejected=0,duplicates=0,late=0,
    processed_at=TIMESTAMP '2026-12-30 10:59:00+00'
WHERE batch_id='B01';

SELECT * FROM citypulse_member4_demo.quality_gate;
SELECT * FROM citypulse_member4_demo.trusted_revenue;
~~~

Expected recovery: five completed trips reconciled, zero mismatches, orphan and duplicate IDs, one-minute freshness and PASS. Trusted net is INR 2,500 (North INR 1,600; South INR 900). Rerun A1–A5 to restore the original failing fixture.

## Conclusion

CityPulse demonstrates the design of a complete mobility data engineering workflow: data collection, batch and streaming processing, validation, layered BigQuery warehousing, deterministic trip lifecycle reconstruction, payment reconciliation and trusted analytics. The team’s local simulation and synthetic demonstrations explain the processing rules and expected results. Full cloud validation requires the agreed GCP environment, integrated source contracts, genuine execution evidence and successful acceptance tests.

---

**Source:** Team E, *DAY-09-FINAL DOCUMENTATION.docx*, HCL Model Hackathon, 30 December 2026. This README consolidates all five technical reports and separates executed local work from expected and planned cloud outcomes.
