Put the key prompts you used here, with what you changed in the output.

Cloud Computing and Data Architectures --- Brightwave Freight Intelligence Platform
Purpose

This document records the main ways AI was used during the project,
representative prompts, and what was changed or checked before using the
output. The prompts below are reconstructed examples that reflect the
work discussed during the project. They are not claimed to be verbatim
historical chat transcripts.

AI was used as a support tool for brainstorming, explaining technical
concepts, reviewing implementation approaches, debugging, organising
evidence and improving written communication. Technical decisions, code
changes and verification remained the student's responsibility.
1. Understanding the project and requirements
Representative prompt
Read the project brief and identify the business problem, the
launch-customer requirements, the existing platform components, the
required deliverables and the acceptance targets. Separate confirmed
facts from assumptions and identify anything that still needs
evidence.

How the output was used and changed
AI helped organise the project requirements into a clearer checklist.
The project was treated as a freight analytics platform that needs to
evolve from a customer-focused solution into a multi-tenant platform for
multiple shippers.

The requirements were kept distinct: - 25 shippers planned. -
Approximately four times the general event volume. - A 20× Brightwave
launch burst target. - Shipment delay alerts within two minutes. - 99.5%
availability target. - Recovery Point Objective (RPO) of no more than
one hour. - Monthly planning budget of $437.50.

These were not described as achieved production results. Targets and
estimates were labelled separately from measured evidence.
2. Existing architecture analysis
Representative prompt
Explain the current freight platform architecture from source events
through ingestion, processing, storage and reporting. Identify the
role of each service and the operational limitations of having
separate air and ocean ingestion paths.

How the output was used and changed
AI helped structure the explanation of V1: - Air shipment events enter
through Pub/Sub. - Ocean shipment events use Kafka on GKE. - Dataflow
and Dataproc support processing and analytics. - GCS stores data and
BigQuery supports analytical queries. - App Engine supports application
and reporting functions. - Terraform manages infrastructure.

The final explanation retained the fact that V1 was functional. The
redesign was not presented as replacing a failed platform; it addresses
the additional complexity of supporting more customers, higher traffic
and stronger tenant separation.
3. V2 architecture design
Representative prompt
Propose a Google Cloud architecture for a freight analytics platform
that must support multiple shippers, higher event volumes, scheduled
imports, streaming ingestion, analytics, customer-facing APIs, retries
and operational monitoring. Explain the data flow and the trade-offs
of the proposed services.

How the output was used and changed
The proposed V2 flow uses: 1. Pub/Sub as the common entry point for
streaming events. 2. Cloud Run Jobs for scheduled imports. 3. Dataflow
for validation, deduplication and enrichment. 4. GCS for raw event
storage and replay/audit needs. 5. BigQuery for analytical storage and
queries. 6. Cloud Run APIs for dashboards, alerts and exports. 7. Tenant
identity and access controls, retries, dead-letter queues and
monitoring.

The design was adjusted to preserve the purpose of each service rather
than treating every service as interchangeable. The architecture was
documented as a proposal; it was not described as fully deployed or
production-validated.
4. Google Cloud service selection and trade-offs
Representative prompt
Compare Pub/Sub and Kafka, Dataflow and Dataproc, GCS and database
storage, BigQuery and Cloud SQL, and Cloud Run and App Engine for this
freight analytics use case. Explain why one option is suitable and
when the alternative might still be preferable.

How the output was used and changed
The service choices were reviewed against operational effort,
scalability, data access patterns and project requirements.
- Pub/Sub: selected as a managed streaming entry point to reduce
  messaging-cluster administration. Kafka may remain useful where
  existing integrations, partitioning or replay requirements justify
  it.
- Dataflow: selected for managed stream processing and event
  transformation. Dataproc remains relevant for Spark-based or
  batch-oriented workloads.
- GCS: used for raw event retention, audit and replay.
- BigQuery: used for analytical queries. Cloud SQL would be more
  appropriate for transactional application configuration.
- Cloud Run: proposed for container-based APIs and scheduled jobs,
  while recognising that scaling and cost behaviour must be tested.
The final report includes trade-offs rather than claiming that the
selected service is always the best option.
5. Terraform and infrastructure as code
Representative prompt
Review the Terraform configuration for consistency and likely errors.
Explain the purpose of the resources and suggest safe validation
steps. Do not assume that a successful validation means the
infrastructure has been deployed successfully.

How the output was used and changed
AI assistance was used to understand infrastructure configuration and
validation steps. Terraform formatting and validation were run across
seven folders.

The results were described accurately as formatting and configuration
validation. They were not presented as proof of a successful production
deployment or as evidence that every cloud service had been tested under
load.

No credentials, service-account keys, Terraform state files or
terraform.tfvars files should be included in the repository.
6. Data pipeline development
Representative prompt
Help review the freight event pipeline from ingestion through
validation, transformation and storage. Identify assumptions about
event fields, timestamps, carrier identifiers and transport mode.
Suggest ways to make the pipeline handle expected input variations
without silently dropping records.

How the output was used and changed
AI helped reason about pipeline structure and field compatibility.
Suggestions were checked against the actual data and code rather than
accepted automatically.

The implementation and documentation distinguish between streaming and
batch-style processing and recognise the need to validate event quality,
duplicate handling and timestamp behaviour.

Only behaviour supported by the available implementation and test
evidence was described as completed.
7. Debugging and implementation issue: reliability_job.py
Representative prompt
Help investigate a merge conflict while integrating
reliability_job.py. Review the field-name differences and suggest a
compatible implementation that supports the available input schemas.
Also check the ocean-mode filter and the SQL file-loading approach.
Explain how each change can be tested.

What was changed
During integration, a merge conflict occurred in reliability_job.py.
The implementation was aligned to support both forms of the relevant
field names: - carrier and carrier_code - event_time and
occurred_at

The ocean filtering used mode='OCEAN'. A fallback for loading SQL
files through SparkFiles was also included where required.
Verification
The Python file compiled successfully, and the available Python tests
passed. The changes were committed as bae0f1d in the project work
discussed.

The report does not claim that this single compilation or test run
proves the complete pipeline is production-ready.
8. Testing and CI/CD
Representative prompt
Suggest a lightweight validation workflow for this repository. Include
Python tests and Terraform formatting and validation. Explain what
each check proves and what it does not prove.

How the output was used and changed
A GitHub Actions workflow was added to automate checks. Python tests
passed, and Terraform formatting and validation passed in seven folders.

The description was kept precise: - Unit tests provide evidence about
the tested code paths. - Terraform validation checks configuration
structure and consistency. - CI makes checks repeatable. - None of these
checks alone proves end-to-end freshness, production availability,
security isolation or recovery performance.
9. Multi-tenant security and access control
Representative prompt
Design a tenant-isolation approach for a multi-tenant freight
analytics platform. Consider identity, API authorisation, BigQuery
access, GCS access and the risk of one shipper seeing another
shipper's data. Identify controls that need implementation and
testing.

How the output was used and changed
The tenant-isolation approach was documented in ADR 002. The design
includes trusted tenant identity, IAM and BigQuery row-level access
controls or authorised views.

The scope was not limited to BigQuery: the API layer and GCS access also
need to enforce tenant boundaries. The report explicitly states that the
security implementation and isolation tests remain to be completed.
10. Data retention and auditability
Representative prompt
Help define a data-retention approach for freight events that supports
operational investigation, auditability and replay while considering
storage cost. Identify the decisions that should be recorded in an
architecture decision record.

How the output was used and changed
The retention and auditability approach was documented in ADR 003.
GCS was retained as the raw-event archive so that original records can
support investigation and replay where appropriate.

Retention periods and operational procedures must be applied and
verified against the actual requirements. The ADR records the design
decision; it does not by itself prove that retention controls are
deployed and working.
11. Reliability, alert freshness and recovery
Representative prompt
Review the proposed reliability approach for a freight alerting
platform. Explain how retries, dead-letter queues, monitoring and
recovery planning contribute to reliability. Suggest how alert
freshness and RPO should be measured.

How the output was used and changed
The design includes retries, dead-letter queues and monitoring. Alert
freshness should be measured from the time an event occurs to the time
the customer receives the alert. The p95 value should be compared with
the two-minute target.

The one-hour RPO is a design target and needs backup and recovery
exercises to verify it. Availability of 99.5% is also a target, not a
production-measured result.
12. Cost analysis
Representative prompt
Check the arithmetic in the monthly planning budget. Show the Dataflow
baseline as a share of the total and calculate the remaining
allowance. Clearly distinguish planning estimates from actual cloud
expenditure.

How the output was used and changed
The budget was presented as: - Total monthly planning budget:
$437.50 - Dataflow baseline estimate: $241.61 - Remaining
allowance: $195.89 - Dataflow share: approximately 55.2% -
Remaining share: approximately 44.8%

These are preliminary planning figures. They are not a validated
production bill. Actual expenditure depends on event volume, processing,
storage, retention, networking, monitoring and customer usage.
13. Capacity and performance analysis
Representative prompt
Create a test plan for a platform expected to support 25 shippers,
around four times the normal event volume and a 20× launch burst.
Identify useful measurements and avoid claiming that a target has been
met without test evidence.

How the output was used and changed
The capacity assumptions were recorded as targets: - 25 shippers
planned. - Approximately 4× general event volume. - 20× Brightwave
launch burst.

Load and burst testing remain outstanding. The report therefore
describes these as planned capacity targets, not validated production
capacity.

Historical analysis covered 189 shipments across DXB--FRA, SIN--LHR and
PVG--ORD, with all shipments in that analysed dataset recorded as on
time. This historical result was kept separate from V2 alert freshness,
availability and recovery performance.
14. Migration and rollback planning
Representative prompt
Create a staged migration plan from the current freight platform to
the proposed multi-tenant design. Include baseline checks, parallel
validation, gradual cutover and a rollback path. Identify what must be
proven before retiring the existing ingestion path.

How the output was used and changed
The migration plan was organised into stages: 1. Inventory the existing
resources, traffic, costs and backup arrangements. 2. Build the V2
foundations and tenant controls. 3. Run V1 and V2 in parallel with
comparable inputs. 4. Reconcile event counts, data quality, duplicates,
latency and freshness. 5. Move traffic gradually after acceptance
criteria are met.

The V1 path remains available as a rollback option. The Kafka/GKE
ocean-ingestion path should not be retired until the replacement has
been validated and the rollback window has ended.
15. Adaptability and future growth
Representative prompt
Review how the proposed architecture could adapt to substantially
higher traffic, customers with stronger isolation requirements,
regional outages and different integration needs. Explain which
changes are design options rather than existing capabilities.

How the output was used and changed
The design discussion identified possible future changes: - Dedicated
storage or databases for customers requiring stronger isolation. -
Retaining Kafka for integrations, partitioning or replay needs. -
Further workload separation and scaling controls for much higher
traffic. - A secondary region, replication and failover for regional
outages. - A separate priority path for time-sensitive alerts.

These were documented as possible future adaptations, not as
capabilities already implemented and tested.
16. Report writing and technical communication
Representative prompt
Help organise the project report using the required five sections:
architecture and rationale, service choices and trade-offs, what was
tried and changed, target performance and budget, and the redesign.
Use clear British English and distinguish implementation evidence from
assumptions and design targets.

How the output was used and changed
AI helped organise the report and improve clarity. The final wording was
reviewed to keep the technical explanation consistent with the project
evidence.

The report retained: - The V1 and V2 architecture explanations. -
Service-selection trade-offs. - The reliability_job.py debugging
example. - Terraform and Python validation evidence. - The
target-versus-measured-status distinction. - Budget calculations. - ADR
002 and ADR 003. - Migration and rollback planning.

Claims about production performance, security and recovery were not
added where there was no supporting test evidence.
17. Presentation and architecture-board preparation
Representative prompt
Prepare likely architecture-board questions about the V1 and V2
designs, service selection, tenant isolation, event failures, alert
freshness, cost, migration, regional outages and the use of AI. Give
concise explanations that I can understand and defend rather than
memorise.

How the output was used and changed
AI was used to organise likely questions and practise explaining the
design decisions. The explanations were checked against the project
architecture and the actual implementation.

During the presentation, the professor asked about risks in the proposed
architecture. The discussion covered higher event volumes, customer data
isolation, service reliability, recovery and cost uncertainty. No
specific architecture changes were requested after that discussion, so
none have been invented in this document.
18. What I did not accept blindly
AI suggestions were treated as ideas to review, not instructions to
follow automatically. In particular:
- A proposed architecture component was only retained when it fitted
  the project requirements and could be explained.
- Design targets were not rewritten as achieved performance results.
- Terraform validation was not described as proof of a successful
  deployment.
- Historical shipment results were not used as proof of alert
  freshness or platform availability.
- Future options such as regional failover and dedicated tenant
  storage were labelled as possible adaptations, not existing
  features.
- Code suggestions were checked through compilation, tests or
  inspection where possible.
19. Verification summary and remaining work
The project work discussed included: - Python tests passing. - Python
compilation succeeding for the updated reliability_job.py. - Terraform
formatting and validation passing in seven folders. - A GitHub Actions
workflow being added. - ADR 002 for tenant isolation. - ADR 003 for
retention and auditability. - A documented V2 design and staged
migration plan.

The following still require further evidence before production readiness
can be claimed: - End-to-end alert freshness measurement. - Load testing
at the expected general volume and launch burst. - Security testing of
tenant isolation across APIs, GCS and BigQuery. - Backup and recovery
exercises to verify the one-hour RPO. - Full production cost
validation. - Availability measurement under realistic operating
conditions.