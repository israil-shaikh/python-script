# Oracle Service Bus 12c Service Development Book
## Industry-Ready Handbook for Real Project Development and Support

Version: 1.0  
Audience: Integration Developers, Middleware Engineers, L2/L3 Support, Technical Leads  
Industries used in examples: Telecom and Banking

---

## How to Use This Book

This handbook is written like a corporate internal training book used in enterprise onboarding.

Each chapter includes:
1. Concept in simple language
2. Architect-level deep dive
3. Why middleware is used in production
4. Real-time telecom example
5. Real-time banking example
6. Hands-on lab in JDeveloper
7. Debugging and support runbook (L2/L3)
8. Interview questions
9. Assignment

---

## Table of Contents

- Chapter 1: Introducing Oracle Service Bus
- Chapter 2: Service Contracts and OSB Application Structure
- Chapter 3: Message Flow and Context Variables
- Chapter 4: Validation and Error Handling Framework
- Chapter 5: Message Transformation (XPath, XSLT, XQuery, nXSD)
- Chapter 6: Routing Patterns
- Chapter 7: Message Enrichment Patterns
- Chapter 8: Concurrent Processing with Split-Join
- Chapter 9: Adapters and Transports
- Chapter 10: Reliable Messaging and QoS
- Chapter 11: Service Bus Security
- Chapter 12: Advanced Features (Caching, SLA, MFT, Resequencing, Maven)
- Chapter 13: Performance and Tuning
- Chapter 14: Monitoring and Production Support Workflow
- Chapter 15: Deployment Lifecycle, Versioning, Logging, and Governance
- Chapter 16: Telecom Integration Blueprint (Real Project)
- Chapter 17: Banking Integration Blueprint (Real Project)
- Final Capstone: Enterprise Omni-Channel Integration

---

## Chapter 1: Introducing Oracle Service Bus

### 1.1 Concept (Simple)
Oracle Service Bus (OSB) is a middleware layer between channels and backend systems.  
It receives requests, validates and transforms data, routes it to the right system, and sends back response.

### 1.2 Architect Deep Dive
OSB provides service virtualization through:
- Proxy Services (consumer-facing contract)
- Business Services (provider-facing endpoint abstraction)
- Pipelines (message mediation logic)
- Policy/security layer (OWSM, access control)

It decouples consumers from backend endpoint changes and supports protocol bridging (SOAP, REST, JMS, File, JCA).

### 1.3 Why Middleware Exists in Production
Without middleware, every channel integrates directly with every backend. That causes:
- Tight coupling
- Repeated transformations
- Inconsistent security and error handling
- High change impact

OSB solves this through centralized mediation and governance.

### 1.4 Real-Time Telecom Example
Use case: SIM activation from mobile app.
Flow:
1. App calls `ActivateSIM` API.
2. OSB validates KYC and mandatory fields.
3. OSB routes to CRM and Inventory systems.
4. OSB enriches response with activation ETA.

Why OSB: CRM endpoint changes often. App contract remains stable because OSB virtualizes provider.

### 1.5 Real-Time Banking Example
Use case: Account profile inquiry from branch app.
Flow:
1. Branch app sends customer request.
2. OSB checks security token and validates payload.
3. OSB transforms request to core banking schema.
4. OSB routes response back in canonical format.

Why OSB: branch channels should not know core banking internal schema.

### 1.6 Hands-On Lab
1. Open JDeveloper.
2. `File -> New -> Application -> Service Bus Application`.
3. Create `CH01_Intro_OSB`.
4. Add a SOAP Proxy Service.
5. Add pipeline `Replace` action and return static response.
6. Deploy to `osb_server1`.
7. Test from OSB Test Console.

Sample request:
```xml
<ns:HelloRequest xmlns:ns="http://book/osb/hello">
  <ns:name>Asha</ns:name>
</ns:HelloRequest>
```

Sample response:
```xml
<ns:HelloResponse xmlns:ns="http://book/osb/hello">
  <ns:message>Hello from OSB Book Lab</ns:message>
</ns:HelloResponse>
```

### 1.7 Debugging and Production Support
Common issues:
- Deployment state `Prepared` not `Active`
- Wrong WSDL target URL
- Pipeline runtime error BEA-38xxxx

Logs:
- `$DOMAIN_HOME/servers/osb_server1/logs/osb_server1.log`
- `$DOMAIN_HOME/servers/AdminServer/logs/AdminServer.log`

L2/L3 runbook:
- L2 validates endpoint and deployment health.
- L3 fixes contract/pipeline and redeploys.

### 1.8 Interview Questions
Beginner:
- What is Proxy Service?
- What is Business Service?

Intermediate:
- Explain service virtualization with OSB.

Scenario:
- Backend URL changed in PROD. How do you handle without channel impact?

### 1.9 Assignment
Create two proxy services using one shared business service and environment-specific endpoint values.

---

## Chapter 2: Service Contracts and OSB Application Structure

### 2.1 Concept (Simple)
WSDL defines service operations.  
XSD defines the structure of request/response data.

### 2.2 Architect Deep Dive
Contract-first design prevents accidental interface changes.
Recommended structure:
```text
/common/xsd
/common/wsdl
/proxy
/business
/pipeline
/transform
/error
/config/env
```

### 2.3 Why Middleware Exists in Production
Contracts are legal agreements between systems.  
OSB ensures contract stability while backend teams evolve independently.

### 2.4 Real-Time Telecom Example
Use case: Recharge inquiry contract remains v1 for 2 years while charging system migrated twice.

### 2.5 Real-Time Banking Example
Use case: Payment validation API must preserve old field names for legacy branch clients; OSB maps to modern core API.

### 2.6 Hands-On Lab
1. Create `CustomerCanonical.xsd`.
2. Create `CustomerService_v1.wsdl`.
3. Create Proxy Service from WSDL.
4. Create Business Service to mock endpoint.
5. Route Proxy -> Business.

Request:
```xml
<cus:getCustomerRequest xmlns:cus="http://book/customer/v1">
  <cus:customerId>C1001</cus:customerId>
</cus:getCustomerRequest>
```

Response:
```xml
<cus:getCustomerResponse xmlns:cus="http://book/customer/v1">
  <cus:customerId>C1001</cus:customerId>
  <cus:status>ACTIVE</cus:status>
</cus:getCustomerResponse>
```

### 2.7 Debugging and Production Support
Common issues:
- Namespace mismatch
- SOAPAction mismatch
- WSDL import missing

WebLogic checks:
1. Validate imported resources.
2. Confirm operation binding.
3. Test with exact namespace payload.

### 2.8 Interview Questions
- Contract-first vs code-first?
- Why canonical schema?

### 2.9 Assignment
Design `AccountBalance_v1` WSDL/XSD and implement proxy-business skeleton.

---

## Chapter 3: Message Flow and Context Variables

### 3.1 Concept (Simple)
Message flow is the sequence of processing stages in OSB.

### 3.2 Architect Deep Dive
Core context variables:
- `$body`, `$header`
- `$inbound`, `$outbound`
- `$fault`

Good design:
- One responsibility per stage
- Correlation ID at entry point
- Reusable template for all services

### 3.3 Why Middleware Exists in Production
Consistent flow design improves troubleshooting speed and reduces random service behavior.

### 3.4 Real-Time Telecom Example
Recharge flow:
Validate -> add correlation ID -> route -> normalize response -> audit log.

### 3.5 Real-Time Banking Example
Fund inquiry flow:
Validate token -> mask account number in logs -> transform -> route to core -> standard response.

### 3.6 Hands-On Lab
1. Add request stage with `Log` and `Assign`.
2. Generate `correlationId`.
3. Add `Replace` action on response.

Response:
```xml
<tel:rechargeResponse xmlns:tel="http://book/telco/recharge/v1">
  <tel:status>SUCCESS</tel:status>
  <tel:correlationId>CORR-001</tel:correlationId>
</tel:rechargeResponse>
```

### 3.7 Debugging and Production Support
Issues:
- Uninitialized variable
- Wrong context path in XPath

L2/L3:
- L2 extracts transaction + correlation ID.
- L3 traces variable path in pipeline.

### 3.8 Interview Questions
- Assign vs Replace?
- What should correlation ID contain?

### 3.9 Assignment
Create a reusable request pipeline template with logging, correlation, validation, and route stage.

---

## Chapter 4: Validation and Error Handling Framework

### 4.1 Concept (Simple)
Validation checks input quality. Error handling gives controlled failure responses.

### 4.2 Architect Deep Dive
Implement global fault framework:
- Error categories: `VAL`, `BUS`, `INT`, `SYS`, `SEC`
- Standard error schema
- Alert severity mapping
- Fault-to-error-code matrix

### 4.3 Why Middleware Exists in Production
Bad inputs should be rejected early.  
Standard errors improve consumer behavior and support triage.

### 4.4 Real-Time Telecom Example
KYC field missing in SIM activation request:
- OSB returns `VAL-4001`
- CRM is never called

### 4.5 Real-Time Banking Example
Transfer request exceeds daily threshold:
- OSB returns `BUS-4091`
- Audit event sent for compliance

### 4.6 Hands-On Lab
1. Add `Validate` action with XSD.
2. Add pipeline Error Handler.
3. Map exception to standard error payload.
4. Add alert for `SYS` and `INT` failures.

Error response:
```xml
<err:errorResponse xmlns:err="http://book/common/error/v1">
  <err:errorCode>VAL-4001</err:errorCode>
  <err:errorMessage>Mandatory field missing</err:errorMessage>
  <err:correlationId>CORR-VAL-01</err:correlationId>
</err:errorResponse>
```

### 4.7 Debugging and Production Support
Issues:
- Catch-all handler hiding root cause
- Fault transformation itself failing

L2:
- Classify incident by error family.

L3:
- Correct validation schema or fault mapping.

### 4.8 Interview Questions
- Business error vs system error?
- What fields must be in enterprise error response?

### 4.9 Assignment
Build one shared error sub-flow and integrate it into three services.

---

## Chapter 5: Message Transformation (XPath, XSLT, XQuery, nXSD)

### 5.1 Concept (Simple)
Transformation converts one data format to another.

### 5.2 Architect Deep Dive
Use:
- XPath: quick field extraction
- XSLT: structure-heavy XML mapping
- XQuery: advanced logic-oriented mapping
- nXSD: non-XML (CSV/fixed-length) to XML conversion

### 5.3 Why Middleware Exists in Production
Backend formats are different across systems.  
OSB avoids forcing channels to understand each backend format.

### 5.4 Real-Time Telecom Example
Mobile app sends canonical recharge request; charging engine expects legacy schema with different tags and currency format.

### 5.5 Real-Time Banking Example
Batch transaction file in fixed-length format converted via nXSD and sent to anti-fraud XML service.

### 5.6 Hands-On Lab
1. Create source and target XSD.
2. Build XSL Map in JDeveloper.
3. Use `Replace` action with XSLT.
4. Build nXSD for CSV input.
5. Test both flows.

Source:
```xml
<ord:createOrderRequest xmlns:ord="http://book/order/v1">
  <ord:orderId>O9001</ord:orderId>
  <ord:amount>999.50</ord:amount>
</ord:createOrderRequest>
```

Mapped target:
```xml
<oms:submitOrder xmlns:oms="http://book/oms/v1">
  <oms:id>O9001</oms:id>
  <oms:total>999.50</oms:total>
</oms:submitOrder>
```

### 5.7 Debugging and Production Support
Issues:
- Namespace mismatch in mapper
- Optional node XPath failure
- nXSD delimiter change from source system

Support steps:
1. Reproduce with actual failing payload.
2. Compare before/after transform.
3. Patch mapper with backward-compatible logic.

### 5.8 Interview Questions
- XSLT vs XQuery?
- What is canonical data model?

### 5.9 Assignment
Implement two-way canonical mapping for one telecom and one banking service.

---

## Chapter 6: Routing Patterns

### 6.1 Concept (Simple)
Routing selects the correct backend system based on message content or rules.

### 6.2 Architect Deep Dive
Routing types:
- Static routing
- Content-based routing
- Dynamic routing using config lookup
- Failover routing

### 6.3 Why Middleware Exists in Production
Routing logic changes frequently during migrations and failovers.  
OSB centralizes this logic so consumers do not change.

### 6.4 Real-Time Telecom Example
Route prepaid and postpaid recharge requests to different charging engines.

### 6.5 Real-Time Banking Example
Route high-value transfers to enhanced fraud engine and regular transfers to standard engine.

### 6.6 Hands-On Lab
1. Create `BS_Prepaid` and `BS_Postpaid`.
2. Add branch condition in pipeline.
3. Add dynamic URI lookup for DR scenario.
4. Test both branches.

### 6.7 Debugging and Production Support
Issues:
- Wrong branch XPath
- Dynamic URI null
- Endpoint down

L2:
- Validate selected route and endpoint health.

L3:
- Fix rule table/branch expression and redeploy.

### 6.8 Interview Questions
- What is content-based routing?
- How will you implement blue/green traffic split in OSB?

### 6.9 Assignment
Build routing for retail/SME/corporate segments with failover endpoint support.

---

## Chapter 7: Message Enrichment Patterns

### 7.1 Concept (Simple)
Enrichment adds extra information by calling another service.

### 7.2 Architect Deep Dive
Enrichment options:
- Service Callout (external service call)
- Java Callout (custom Java utility)

Design rules:
- Set timeout budget
- Mark mandatory vs optional enrichment
- Define fallback defaults

### 7.3 Why Middleware Exists in Production
Shared enrichment logic in OSB avoids duplicate calls and inconsistent behavior across channels.

### 7.4 Real-Time Telecom Example
Before recharge, fetch subscriber region and plan category from profile service.

### 7.5 Real-Time Banking Example
Before transfer, fetch customer risk profile and branch code metadata.

### 7.6 Hands-On Lab
1. Create business service for profile lookup.
2. Add service callout and store response in variable.
3. Merge enrichment fields in outbound request.
4. Add optional Java callout for masking helper.

### 7.7 Debugging and Production Support
Issues:
- Callout timeout
- Null enrichment variable
- Java class loading issue

L2:
- Check enrichment endpoint SLA.

L3:
- Add fallback path and improve timeout/retry strategy.

### 7.8 Interview Questions
- Route vs service callout?
- How to avoid cascading failures during enrichment?

### 7.9 Assignment
Implement mandatory + optional enrichment branch with fallback and metrics.

---

## Chapter 8: Concurrent Processing with Split-Join

### 8.1 Concept (Simple)
Split-Join allows calling multiple services in parallel and joining results.

### 8.2 Architect Deep Dive
Pattern: fan-out and fan-in aggregation with:
- branch timeouts
- partial failure strategy
- bounded parallelism

### 8.3 Why Middleware Exists in Production
Users need one combined response quickly.  
Parallel calls reduce latency vs sequential calls.

### 8.4 Real-Time Telecom Example
Self-care dashboard combines balance, active packs, and data usage.

### 8.5 Real-Time Banking Example
Customer 360 combines account summary, card status, and loan eligibility.

### 8.6 Hands-On Lab
1. Create split-join resource.
2. Add three parallel invoke branches.
3. Join and map final response.
4. Add default value for optional branch failure.

### 8.7 Debugging and Production Support
Issues:
- One slow branch causing total timeout
- join map missing result
- thread saturation under peak traffic

L2:
- Identify failing branch from logs.

L3:
- tune work manager + timeout + fallback design.

### 8.8 Interview Questions
- What is fan-in/fan-out?
- How to design partial success response?

### 8.9 Assignment
Build split-join dashboard with three mandatory and one optional backend call.

---

## Chapter 9: Adapters and Transports

### 9.1 Concept (Simple)
Transports/adapters connect OSB to systems over HTTP, JMS, DB, files, and SOA-direct.

### 9.2 Architect Deep Dive
Key transports:
- HTTP/SOAP
- REST binding
- JMS
- File/FTP/MFT
- JCA adapters
- SOA-Direct

### 9.3 Why Middleware Exists in Production
Enterprises run mixed technology stacks.  
OSB bridges modern and legacy systems without rewriting all applications.

### 9.4 Real-Time Telecom Example
Expose legacy SOAP recharge status as REST endpoint for mobile app.

### 9.5 Real-Time Banking Example
Consume JMS transaction event and route normalized message to AML service.

### 9.6 Hands-On Lab
1. Create SOAP business service.
2. Create REST proxy `/orders/{orderId}`.
3. Map REST path param to SOAP request.
4. Transform SOAP response to REST JSON.
5. Test via Postman.

Sample REST response:
```json
{
  "orderId": "O9001",
  "status": "DELIVERED"
}
```

### 9.7 Debugging and Production Support
Issues:
- HTTP media type mismatch
- JMS JNDI not found
- Adapter targeting not correct

Support:
1. Validate JNDI and targeting in WebLogic.
2. Check transport-specific logs.
3. Replay with request capture.

### 9.8 Interview Questions
- Why use REST facade over SOAP?
- What is SOA-Direct use case?

### 9.9 Assignment
Create one SOAP-to-REST mediation and one JMS inbound flow with error queue.

---

## Chapter 10: Reliable Messaging and QoS

### 10.1 Concept (Simple)
Reliable messaging makes sure messages are delivered even during failures.

### 10.2 Architect Deep Dive
Core controls:
- persistent JMS queues
- retry and redelivery
- dead letter queue (DLQ)
- idempotency key

### 10.3 Why Middleware Exists in Production
Revenue-critical events (charges, transfers) must not be lost.

### 10.4 Real-Time Telecom Example
Recharge debit events are queued durably and retried when charging backend is down.

### 10.5 Real-Time Banking Example
Transaction notification events retried with DLQ and reconciliation job.

### 10.6 Hands-On Lab
1. Configure JMS module, CF, queues in WebLogic.
2. Create OSB JMS proxy.
3. Configure retry + redelivery + DLQ.
4. Stop backend temporarily and observe behavior.

Ack response:
```xml
<txn:ack xmlns:txn="http://book/txn/v1">
  <txn:eventId>E9001</txn:eventId>
  <txn:status>ACCEPTED</txn:status>
</txn:ack>
```

### 10.7 Debugging and Production Support
Issues:
- Queue depth growth
- poison messages
- repeated rollback

L2:
- Monitor queue depth and redelivery count.

L3:
- implement idempotency and poison message handling.

### 10.8 Interview Questions
- At-least-once vs exactly-once?
- What is poison message?

### 10.9 Assignment
Implement reliable recharge queue with idempotency and DLQ alerts.

---

## Chapter 11: Service Bus Security

### 11.1 Concept (Simple)
Security controls who can call services and protects message confidentiality/integrity.

### 11.2 Architect Deep Dive
Layers:
- TLS/mTLS
- WS-Security via OWSM
- Access control policies
- Service account credential mapping

### 11.3 Why Middleware Exists in Production
Centralized security avoids inconsistent controls across dozens of services.

### 11.4 Real-Time Telecom Example
Partner API calls secured with mTLS and role-based access.

### 11.5 Real-Time Banking Example
Payment instruction signed and encrypted using WS-Security policies.

### 11.6 Hands-On Lab
1. Attach OWSM policy in EM.
2. Configure service account in OSB business service.
3. Configure role policy in WebLogic realm.
4. Test valid and invalid credentials.

Security fault:
```xml
<err:errorResponse xmlns:err="http://book/common/error/v1">
  <err:errorCode>SEC-401</err:errorCode>
  <err:errorMessage>Authentication failed</err:errorMessage>
</err:errorResponse>
```

### 11.7 Debugging and Production Support
Issues:
- cert expired
- keystore alias mismatch
- policy attached to wrong endpoint

Support:
- L2 validates cert health and failure rate.
- L3 handles cert rollover and policy correction.

### 11.8 Interview Questions
- Transport security vs message security?
- How to plan certificate rollover?

### 11.9 Assignment
Secure one transfer service with mTLS + policy + authorization matrix.

---

## Chapter 12: Advanced Features (Caching, SLA, MFT, Resequencing, Maven)

### 12.1 Concept (Simple)
Advanced features improve speed, stability, and release maturity.

### 12.2 Architect Deep Dive
- Service result caching for reference data
- SLA alerts for proactive monitoring
- MFT integration for file movement
- message resequencing for ordered processing
- Maven for build automation

### 12.3 Why Middleware Exists in Production
Operations need proactive alerts and efficient release pipelines, not only runtime logic.

### 12.4 Real-Time Telecom Example
Cache circle metadata for campaign spike traffic; SLA alert when profile lookup latency exceeds threshold.

### 12.5 Real-Time Banking Example
Resequence transaction updates to avoid out-of-order ledger posting.

### 12.6 Hands-On Lab
1. Enable result caching (TTL and key).
2. Configure SLA alert > 1500 ms.
3. Build and package with Maven (`mvn clean package`).
4. Simulate latency and observe alert.

### 12.7 Debugging and Production Support
Issues:
- stale cache
- alert storms
- environment property mismatch in CI

L2:
- tune alert threshold and route notifications.

L3:
- refine cache key and deployment property model.

### 12.8 Interview Questions
- How do you choose cache TTL?
- Why message resequencing?

### 12.9 Assignment
Implement one cached service with SLA alert and Maven-based deployment script.

---

## Chapter 13: Performance and Tuning

### 13.1 Concept (Simple)
Performance tuning keeps response times low and throughput stable.

### 13.2 Architect Deep Dive
Critical tuning points:
- Thread/work manager
- Connection pools
- Timeout hierarchy: client > OSB > backend
- payload size optimization
- cache and transformation optimization

### 13.3 Telecom Real-Time Example
Monthly recharge offer campaign causes 6x traffic spike.  
Tuning done:
- Increased managed server threads
- enabled caching for static reference data
- reduced enrichment timeout

### 13.4 Banking Real-Time Example
Salary day transfer load causes queue growth.  
Tuning done:
- JMS consumer scaling
- split-join timeout adjustments
- backend connection pool increase

### 13.5 Lab
1. Baseline latency.
2. Apply one tuning at a time.
3. Compare P95 latency and error rate.

### 13.6 Debugging
Look for:
- stuck threads
- GC pressure
- high queue depth

---

## Chapter 14: Monitoring and Production Support Workflow

### 14.1 Monitoring Stack
- Enterprise Manager
- WebLogic logs
- centralized logging (ELK/Splunk)
- alerting (mail/JMS/incident platform)

### 14.2 L1/L2/L3 Responsibilities
L1:
- uptime and alert acknowledgement

L2:
- service health, logs, endpoint checks, queue depth

L3:
- root cause analysis, code/config fix, permanent corrective actions

### 14.3 Telecom Real-Time Incident
Incident: recharge failure spike.  
L2 finds charging endpoint timeout.  
L3 applies temporary route to DR endpoint and tunes timeout.

### 14.4 Banking Real-Time Incident
Incident: duplicate transfer complaint.  
L2 traces duplicate event in retries.  
L3 adds idempotency check and poison message handling.

### 14.5 Standard Incident Workflow
1. Detect
2. Triage
3. Mitigate
4. Fix
5. RCA
6. Preventive action

---

## Chapter 15: Deployment Lifecycle, Versioning, Logging, Governance

### 15.1 Deployment Lifecycle
DEV -> TEST -> UAT -> PROD with approvals and smoke tests.

### 15.2 Versioning Strategy
- Namespace and endpoint version (`v1`, `v2`)
- keep parallel versions during migration
- deprecation plan with dates

### 15.3 Logging Strategy
Mandatory fields:
- correlationId
- service/operation
- source channel
- start/end time
- error code

Never log:
- full account number
- full card number
- passwords/tokens

### 15.4 Governance Controls
- naming standards
- code review checklist
- reusable templates
- release gates

### 15.5 Telecom and Banking Real-Time Governance Example
Telecom: one central canonical model for subscriber domains.  
Banking: strict interface version approval board to satisfy audit/compliance.

---

## Chapter 16: Telecom Integration Blueprint (Real Project)

### 16.1 Business Scope
Omni-channel telecom platform for:
- SIM activation
- recharge
- customer dashboard
- notification

### 16.2 OSB Role
- channel decoupling
- canonical model
- routing to CRM/Billing/Inventory
- real-time and async integration

### 16.3 High-Level Flow
```text
Mobile App -> API Gateway -> OSB
OSB -> CRM
OSB -> Billing
OSB -> Inventory
OSB -> JMS (async events)
```

### 16.4 Example APIs
- `POST /sim/activate`
- `POST /recharge`
- `GET /dashboard/{msisdn}`

### 16.5 Production Realities
- peak traffic during campaign hours
- partial backend outages
- strict response SLA for mobile channel

---

## Chapter 17: Banking Integration Blueprint (Real Project)

### 17.1 Business Scope
Digital banking integration for:
- account profile inquiry
- fund transfer pre-check
- payment status
- compliance/audit feed

### 17.2 OSB Role
- security enforcement
- transformation to core banking schemas
- orchestration mediation to fraud/AML services
- reliable event delivery

### 17.3 High-Level Flow
```text
Branch/Web App -> API Gateway -> OSB
OSB -> Core Banking
OSB -> Fraud Service
OSB -> AML Service
OSB -> Audit Queue
```

### 17.4 Production Realities
- strict audit and traceability
- low tolerance for duplicate transactions
- planned certificate rotations and policy updates

---

## Final Capstone: Enterprise Omni-Channel Integration

### Objective
Build one complete OSB solution with:
- contract-first design
- message flow template
- validation and global error framework
- transformation
- routing
- enrichment
- split-join aggregation
- transport mediation
- reliable messaging
- security policy
- cache and SLA alerts
- CI packaging with Maven

### Mandatory Deliverables
1. Deployable OSB project
2. Service contract package
3. Error code catalog
4. Logging matrix
5. Support runbook (L2/L3)
6. Deployment checklist
7. One RCA document from simulated incident

### Evaluation Rubric
- Functional correctness: 30%
- Production readiness: 25%
- Security and reliability: 20%
- Support readiness: 15%
- Documentation quality: 10%

---

## Appendix A: Real-Time Example Matrix (Concept to Industry)

| Concept | Telecom Real-Time Example | Banking Real-Time Example |
|---|---|---|
| Contract-first | Recharge v1 stable during billing migration | Payment inquiry contract stable during core upgrade |
| Message flow | Correlation ID in recharge flow | Masked account logs in inquiry flow |
| Validation | KYC mandatory check | AML field mandatory check |
| Transformation | Canonical to charging schema | Branch schema to core schema |
| Routing | Prepaid vs postpaid engine | High-value vs regular fraud path |
| Enrichment | Subscriber profile enrichment | Risk profile enrichment |
| Split-join | Balance + offers + usage | Accounts + cards + loans |
| Transport | SOAP-to-REST for mobile app | JMS event to AML pipeline |
| Reliability | Durable recharge events | Durable transfer notification |
| Security | Partner mTLS | WS-Security signed messages |
| Caching | Circle metadata cache | Branch metadata cache |
| SLA | Recharge latency alert | Transfer pre-check latency alert |

---

## Appendix B: Interview Master Set

### Beginner
1. Why OSB instead of direct integration?
2. What are Proxy and Business services?
3. What is an XSD validation?

### Intermediate
1. How do you design global error handling?
2. How do you implement reliable messaging with DLQ?
3. How do you secure OSB services end-to-end?

### Scenario-Based
1. Queue depth suddenly increases to 500k. What actions in first 30 minutes?
2. Certificate expired in PROD. What immediate and preventive steps?
3. Backend response changed without notice. How do you protect channels?

---

## Appendix C: 90-Day Job Readiness Plan

### Days 1-30
- Build 5 basic proxy-business flows
- Practice transformation and validation labs daily
- Learn logs and OSB test console deeply

### Days 31-60
- Build reusable framework (error, logging, template)
- implement routing, enrichment, split-join
- run mock L2 support shifts

### Days 61-90
- Complete capstone
- conduct production simulation incidents
- prepare interview and architecture presentation

---

## Final Note for Trainers and Learners
This book is designed to produce engineers who can develop integrations and also support them in production.  
The strongest OSB engineers are those who can explain both: "how it works" and "how to fix it at 2 AM during outage".

