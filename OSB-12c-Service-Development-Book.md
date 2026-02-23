# Oracle Service Bus 12c Service Development Book
## Real Enterprise Handbook (Telecom + Banking Focus)

Authoring style: Corporate internal training handbook  
Target role: Integration Developer, Middleware Engineer, L2/L3 Support Engineer  
Goal: Make you production-ready, not just exam-ready

---

## Preface: Why this book was rewritten

This edition is intentionally explanatory.

Many OSB materials list features like "routing", "transformation", "security", but do not explain:
- why those features exist in real projects
- what exactly happens in production at runtime
- what breaks at 2 AM during incident calls
- how telecom and banking teams actually use middleware day-to-day

This book answers those questions using real-world style scenarios and practical labs.

---

## How to read this book

Every chapter follows the same structure:
1. **Plain language**: understand the concept quickly.
2. **Architect view**: understand design decisions and trade-offs.
3. **Telecom real-time story**: realistic production usage.
4. **Banking real-time story**: realistic production usage.
5. **Step-by-step runtime journey**: what OSB does internally.
6. **Hands-on lab**: exact JDeveloper actions.
7. **Production debugging**: logs, triage, and L2/L3 actions.
8. **Interview and assignment**: job preparation.

---

## Part 1 - Foundations

## Chapter 1: What middleware means in real enterprises

### 1.1 Plain language
Middleware is the communication control layer between applications.  
It helps systems talk to each other safely, consistently, and reliably.

### 1.2 Architect view
In large organizations, systems are built by different teams over many years:
- mobile apps
- web apps
- CRM
- billing
- core banking
- fraud engines
- batch systems

If every system calls every other system directly, integration becomes a dependency mess.

Middleware (OSB in this case) introduces:
- contract stability
- protocol mediation
- centralized security
- standardized error handling
- observability and supportability

### 1.3 Telecom real-time story
Scenario: prepaid recharge from mobile app.

Without middleware:
- app team must know charging API details
- app breaks every time billing team changes API format
- no central audit/correlation

With OSB:
- app calls one stable contract
- OSB transforms and routes to charging system
- OSB logs correlation ID and masks sensitive fields

### 1.4 Banking real-time story
Scenario: branch app asks for customer profile.

Without middleware:
- branch systems depend directly on core banking schemas
- schema changes force branch app releases
- security policy inconsistent

With OSB:
- branch channels call one canonical service
- OSB maps to core banking format
- centralized policy and audit controls remain consistent

### 1.5 Runtime journey (inside OSB)
1. Request arrives at Proxy Service.
2. OSB validates structure.
3. OSB enriches headers (correlation ID, channel ID).
4. OSB transforms payload to target schema.
5. OSB routes to Business Service endpoint.
6. Response is normalized and returned.
7. Errors are converted to enterprise standard fault schema.

### 1.6 Hands-on lab
Goal: create first proxy that returns a static response.

Steps:
1. Open JDeveloper.
2. `File -> New -> Applications -> Service Bus Application`.
3. Name: `CH01_Foundation`.
4. Right-click project -> `New -> Proxy Service`.
5. Select SOAP, WSDL-based.
6. Create pipeline with one `Replace` action.
7. Deploy to `osb_server1`.
8. Test from Service Bus Console.

Request:
```xml
<ns:HelloRequest xmlns:ns="http://book/osb/hello/v1">
  <ns:name>Neha</ns:name>
</ns:HelloRequest>
```

Response:
```xml
<ns:HelloResponse xmlns:ns="http://book/osb/hello/v1">
  <ns:message>Hello from OSB</ns:message>
</ns:HelloResponse>
```

### 1.7 Production debugging
Common failures:
- endpoint inactive after deployment
- wrong WSDL target namespace
- route not configured

Logs:
- `$DOMAIN_HOME/servers/osb_server1/logs/osb_server1.log`
- `$DOMAIN_HOME/servers/AdminServer/logs/AdminServer.log`

L2 actions:
- verify server/deployment health
- retest endpoint

L3 actions:
- fix contract/pipeline and redeploy

### 1.8 Interview quick check
- Why is middleware needed even in microservice environments?
- Explain service virtualization in 60 seconds.

### 1.9 Assignment
Create two customer-facing proxy services pointing to one shared business service.

---

## Chapter 2: OSB vs SOA Suite vs API Gateway

### 2.1 Plain language
- API Gateway: edge security and API traffic controls.
- OSB: mediation and integration backbone.
- SOA Suite: business process orchestration and long-running flows.

### 2.2 Architect view
These products are complementary, not interchangeable.

Typical layering:
```text
Client -> API Gateway -> OSB -> SOA/Backends
```

### 2.3 Telecom real-time story
A telecom app uses:
- API Gateway for OAuth and throttling
- OSB for recharge routing and transformation
- SOA for long-running order fulfillment workflow

### 2.4 Banking real-time story
A banking transfer uses:
- API Gateway for secure internet exposure
- OSB for contract mediation to fraud/core services
- SOA for multi-step approval process with human task

### 2.5 Why this matters in production
Wrong placement causes problems:
- too much logic at gateway -> weak enterprise mediation
- too much orchestration in OSB -> poor maintainability

Rule:
- Gateway handles edge concerns
- OSB handles mediation concerns
- SOA handles orchestration concerns

### 2.6 Hands-on lab
Create one sample design doc with:
- one endpoint at gateway layer
- one mediation flow at OSB layer
- one orchestration candidate in SOA layer

### 2.7 Production debugging lens
If incident occurs, first identify layer:
- auth failure at gateway
- transformation/routing failure at OSB
- process/state failure at SOA

### 2.8 Assignment
Given 8 integration use cases, classify each as Gateway/OSB/SOA responsibility.

---

## Part 2 - Core OSB Service Development

## Chapter 3: Contracts (WSDL/XSD) and project structure

### 3.1 Plain language
WSDL is the service agreement.  
XSD is the data grammar.

### 3.2 Architect view
Contract-first design prevents accidental breaking changes.

Recommended foldering:
```text
/common/wsdl
/common/xsd
/proxy
/business
/pipeline
/transform
/error
/config/env
```

### 3.3 Telecom real-time story
Recharge API version `v1` stayed stable for 24 months while charging backend changed twice.

How:
- OSB kept `v1` proxy contract stable
- only business service endpoint + transform changed

### 3.4 Banking real-time story
Legacy branch channel still sends old field `custNo`.  
Core banking now expects `partyId`.

OSB maps old field to new field, preventing branch-side rework.

### 3.5 Runtime journey
1. Proxy receives request based on WSDL operation.
2. OSB validates against XSD.
3. Pipeline processes normalized canonical message.
4. Business service sends target contract.

### 3.6 Hands-on lab
1. Create `CustomerCanonical.xsd`.
2. Create `CustomerService_v1.wsdl`.
3. Create proxy from WSDL.
4. Create business service with mock endpoint.
5. Route request.

Request:
```xml
<cus:getCustomerRequest xmlns:cus="http://book/customer/v1">
  <cus:customerId>C12001</cus:customerId>
</cus:getCustomerRequest>
```

Response:
```xml
<cus:getCustomerResponse xmlns:cus="http://book/customer/v1">
  <cus:customerId>C12001</cus:customerId>
  <cus:status>ACTIVE</cus:status>
</cus:getCustomerResponse>
```

### 3.7 Production debugging
Issues:
- namespace mismatch
- operation not resolved
- invalid SOAPAction

WebLogic path:
1. Check deployed WSDL.
2. Compare request namespace/operation exactly.
3. review parser errors in managed server logs.

### 3.8 Assignment
Define contract and scaffolding for `AccountBalance_v1`.

---

## Chapter 4: Message flow and context variables

### 4.1 Plain language
Message flow is the processing path request follows inside OSB.

### 4.2 Architect view
Critical variables:
- `$body` message payload
- `$header` SOAP/transport headers
- `$inbound` request metadata
- `$outbound` response metadata
- `$fault` error object

Strong practice:
- one stage = one purpose
- log with correlation ID
- do not overuse heavy expressions in every stage

### 4.3 Telecom real-time story
Recharge request flow:
1. receive request
2. validate plan and amount
3. attach `correlationId`
4. route based on prepaid/postpaid
5. normalize response

### 4.4 Banking real-time story
Profile inquiry flow:
1. validate account identifier
2. mask account number in logs
3. transform to core request
4. normalize response with standard status fields

### 4.5 Hands-on lab
1. Add `Log` action for request start.
2. Add `Assign` for `correlationId`.
3. Add `Replace` to include `correlationId` in response.

Response:
```xml
<tel:rechargeResponse xmlns:tel="http://book/telco/recharge/v1">
  <tel:status>SUCCESS</tel:status>
  <tel:correlationId>CORR-20260223-001</tel:correlationId>
</tel:rechargeResponse>
```

### 4.6 Production debugging
Frequent errors:
- variable not initialized
- wrong XPath context
- response mapping from wrong variable

L2:
- capture payload + correlation ID

L3:
- stage-by-stage variable inspection in test console

### 4.7 Assignment
Create a reusable pipeline template for all inbound services.

---

## Chapter 5: Validation and enterprise error handling

### 5.1 Plain language
Validation blocks bad input.  
Error handling gives controlled responses.

### 5.2 Architect view
Enterprise error framework:
- schema validation
- business validation
- standardized fault payload
- error code taxonomy: `VAL`, `BUS`, `INT`, `SYS`, `SEC`
- alerting for technical failures

### 5.3 Telecom real-time story
SIM activation fails when KYC document type is missing.

Expected behavior:
- return `VAL-4001`
- do not call CRM
- log correlation + channel

### 5.4 Banking real-time story
Fund transfer blocked by rule: amount above customer limit.

Expected behavior:
- return business error `BUS-4092`
- push audit event for compliance report

### 5.5 Hands-on lab
1. Add `Validate` action using request XSD.
2. Configure error handler in pipeline pair.
3. Map all errors to common error response.
4. Trigger invalid request test.

Error response:
```xml
<err:errorResponse xmlns:err="http://book/common/error/v1">
  <err:errorCode>VAL-4001</err:errorCode>
  <err:errorMessage>Mandatory field missing</err:errorMessage>
  <err:correlationId>CORR-VAL-001</err:correlationId>
</err:errorResponse>
```

### 5.6 Production debugging
Problems:
- generic catch-all hides root cause
- fault handler itself fails during transform

Support steps:
1. identify error family
2. trace original exception
3. verify fault mapping and alert behavior

### 5.7 Assignment
Implement shared error sub-flow and integrate into three services.

---

## Chapter 6: Transformation (XPath, XSLT, XQuery, nXSD)

### 6.1 Plain language
Transformation translates messages between different formats.

### 6.2 Architect view
Use the right tool:
- XPath for simple extraction
- XSLT for document-structure mapping
- XQuery for complex conditional logic
- nXSD for CSV/fixed-length non-XML formats

### 6.3 Telecom real-time story
Mobile recharge request canonical format must be transformed to a legacy charging schema with different field names and nested structure.

### 6.4 Banking real-time story
Branch batch file in fixed-length format converted through nXSD and submitted as XML to AML screening.

### 6.5 Hands-on lab
1. Create source and target XSDs.
2. Build XSL map in mapper.
3. Add pipeline `Replace` transform action.
4. Build nXSD for CSV sample.

Source:
```xml
<ord:createOrderRequest xmlns:ord="http://book/order/v1">
  <ord:orderId>O1001</ord:orderId>
  <ord:amount>1299.00</ord:amount>
</ord:createOrderRequest>
```

Target:
```xml
<oms:submitOrder xmlns:oms="http://book/oms/v1">
  <oms:id>O1001</oms:id>
  <oms:total>1299.00</oms:total>
</oms:submitOrder>
```

### 6.6 Production debugging
Frequent failures:
- namespace mismatch
- optional node not checked
- vendor changed CSV delimiter

L2/L3 approach:
1. capture failing payload
2. run side-by-side before/after mapping
3. patch mapper with backward-compatible condition

### 6.7 Assignment
Build one telecom and one banking transformation with positive and negative test payloads.

---

## Chapter 7: Routing patterns (content-based and dynamic)

### 7.1 Plain language
Routing chooses where the message should go.

### 7.2 Architect view
Routing styles:
- static
- content-based
- dynamic endpoint selection
- failover routing

### 7.3 Telecom real-time story
Prepaid recharges go to `ChargingA`.  
Postpaid recharges go to `ChargingB`.

Disaster mode:
- if `ChargingA` unavailable, route to DR endpoint.

### 7.4 Banking real-time story
Transfers above threshold route to enhanced fraud service, while normal transfers use standard service.

### 7.5 Hands-on lab
1. Create two business services.
2. Add branch condition on `planType`.
3. Add dynamic URI variable from config file.
4. Route and test both conditions.

### 7.6 Production debugging
Common defects:
- wrong branch XPath
- null dynamic URI
- invalid endpoint certificate

L2:
- verify chosen path and endpoint status

L3:
- fix route logic/config and deploy patch

### 7.7 Assignment
Implement route matrix for retail, SME, and corporate traffic.

---

## Chapter 8: Enrichment patterns (service callout and java callout)

### 8.1 Plain language
Enrichment means adding required data from another source before routing.

### 8.2 Architect view
Enrichment design checklist:
- mandatory vs optional enrichment fields
- timeout budget
- retry strategy
- fallback default behavior

### 8.3 Telecom real-time story
Recharge request enriched with subscriber region and product category from profile service.

### 8.4 Banking real-time story
Transfer pre-check enriched with customer risk tier and sanction list profile.

### 8.5 Hands-on lab
1. Create profile lookup business service.
2. Add service callout action.
3. store response in `varProfile`.
4. merge enrichment field into outbound request.
5. optionally add java callout for custom masking.

### 8.6 Production debugging
Issues:
- callout timeout
- null enrichment variable
- java class dependency missing

L2:
- check dependency service latency

L3:
- enforce fallback values and isolate optional failures

### 8.7 Assignment
Build enrichment with one mandatory and one optional field branch.

---

## Chapter 9: Split-join and concurrent calls

### 9.1 Plain language
Split-join calls multiple services in parallel and combines responses.

### 9.2 Architect view
Useful for low-latency aggregation APIs.  
Requires:
- branch timeout management
- partial failure handling
- bounded thread usage

### 9.3 Telecom real-time story
Customer dashboard returns:
- balance
- active offers
- data usage
from three backend systems in one response.

### 9.4 Banking real-time story
Customer 360 API returns account summary, card status, and loan status together.

### 9.5 Hands-on lab
1. Create split-join resource.
2. Add three parallel invokes.
3. set per-branch timeout.
4. join and map final response.

Response:
```xml
<tel:dashboardResponse xmlns:tel="http://book/telco/dashboard/v1">
  <tel:balance>245.50</tel:balance>
  <tel:offerCount>3</tel:offerCount>
  <tel:dataUsageMb>1024</tel:dataUsageMb>
</tel:dashboardResponse>
```

### 9.6 Production debugging
Issue patterns:
- one branch slows down all requests
- join map fails if one branch returns null
- thread pool saturation at peak traffic

L2:
- identify failing branch by correlation trace

L3:
- tune timeout and fallback rules; optimize work manager

### 9.7 Assignment
Implement split-join with three mandatory and one optional call.

---

## Chapter 10: Adapters and transports

### 10.1 Plain language
OSB uses transports/adapters to connect to different systems (REST, SOAP, JMS, DB, files).

### 10.2 Architect view
Common enterprise patterns:
- SOAP to REST facade
- JMS consumer to SOAP/REST backend
- file ingestion via MFT + adapter
- SOA-direct for internal composite calls

### 10.3 Telecom real-time story
Legacy SOAP recharge status service exposed as REST for modern mobile app.

### 10.4 Banking real-time story
JMS transaction event consumed and normalized before AML system processing.

### 10.5 Hands-on lab
1. Create SOAP business service.
2. Create REST proxy with path `/orders/{orderId}`.
3. map REST input to SOAP request.
4. transform SOAP output to JSON response.

REST output:
```json
{
  "orderId": "O1001",
  "status": "SHIPPED",
  "eta": "2026-02-25"
}
```

### 10.6 Production debugging
Failures:
- media-type mismatch (415)
- adapter JNDI target issue
- transport policy mismatch

Troubleshooting:
1. validate transport binding
2. validate JNDI targeting
3. replay request in test and external tool

### 10.7 Assignment
Implement one SOAP-to-REST service and one JMS inbound flow.

---

## Chapter 11: Reliable messaging and QoS

### 11.1 Plain language
Reliable messaging ensures messages are not lost during temporary failures.

### 11.2 Architect view
Core mechanisms:
- persistent JMS queue
- retry/redelivery
- dead-letter queue (DLQ)
- idempotency key to avoid duplicates

### 11.3 Telecom real-time story
Recharge debit event is stored in persistent queue during charging outage and retried once service recovers.

### 11.4 Banking real-time story
Payment notification event retried with backoff; if still failing, moved to DLQ for controlled reprocessing.

### 11.5 Hands-on lab
1. configure JMS server/module/queue/CF.
2. create OSB JMS proxy.
3. set retry count and redelivery delay.
4. configure DLQ.
5. simulate backend downtime.

Ack:
```xml
<txn:ack xmlns:txn="http://book/txn/v1">
  <txn:eventId>E10001</txn:eventId>
  <txn:status>ACCEPTED</txn:status>
</txn:ack>
```

### 11.6 Production debugging
Incident patterns:
- queue depth increasing
- same message rolling back repeatedly
- duplicate transaction side effects

L2:
- monitor queue depth and retries

L3:
- implement poison message strategy + idempotency controls

### 11.7 Assignment
Create reliable queue flow for recharge/banking notification event with DLQ alert.

---

## Chapter 12: Security in OSB

### 12.1 Plain language
Security means controlling access and protecting data.

### 12.2 Architect view
Security stack:
- TLS/mTLS
- WS-Security policy via OWSM
- authorization policies (who can call what)
- service accounts for backend calls

### 12.3 Telecom real-time story
Partner API secured with mTLS and role-based authorization to prevent unauthorized bulk recharge requests.

### 12.4 Banking real-time story
Payment instruction signed and encrypted end-to-end for regulatory compliance.

### 12.5 Hands-on lab
1. attach OWSM policy in EM.
2. configure service account in business service.
3. configure role policy in WebLogic realm.
4. test valid and invalid credentials.

Fault:
```xml
<err:errorResponse xmlns:err="http://book/common/error/v1">
  <err:errorCode>SEC-401</err:errorCode>
  <err:errorMessage>Authentication failed</err:errorMessage>
</err:errorResponse>
```

### 12.6 Production debugging
Frequent incidents:
- certificate expiry
- alias mismatch
- policy attached at wrong scope

L2:
- cert expiry checks and auth failure pattern analysis

L3:
- certificate rollover and policy correction

### 12.7 Assignment
Secure one transfer service with mTLS + authorization matrix.

---

## Chapter 13: Advanced capabilities (caching, SLA alerts, MFT, resequencing, Maven)

### 13.1 Plain language
Advanced features improve speed, resilience, and release quality.

### 13.2 Architect view
- **Caching**: reduce repeat calls for slow-changing data
- **SLA alerts**: proactive incident detection
- **MFT integration**: secure file movement
- **Resequencing**: maintain correct event order
- **Maven CI**: repeatable build/deploy pipeline

### 13.3 Telecom real-time story
Circle metadata cached for 120 seconds during campaign surge, reducing profile lookups by 70 percent.

### 13.4 Banking real-time story
Out-of-order transaction updates resequenced before ledger posting to avoid balance inconsistencies.

### 13.5 Hands-on lab
1. enable result caching with TTL and cache key.
2. configure SLA alert for response time > 1500 ms.
3. run `mvn clean package`.
4. test alert and cache behavior.

Response sample:
```xml
<ref:getCircleResponse xmlns:ref="http://book/reference/v1">
  <ref:circle>DELHI</ref:circle>
  <ref:networkType>4G</ref:networkType>
</ref:getCircleResponse>
```

### 13.6 Production debugging
Risks:
- stale cache values
- alert storm from poor thresholds
- CI build success but wrong env config at runtime

L2:
- threshold tuning and alert routing checks

L3:
- cache key redesign and deployment property governance

### 13.7 Assignment
Implement one cache-enabled service with SLA alerts and Maven packaging pipeline.

---

## Part 3 - Production Engineering

## Chapter 14: Performance and tuning

### 14.1 Plain language
Performance tuning keeps services fast and stable under high load.

### 14.2 Architect view
Checklist:
- thread/work manager sizing
- backend connection pool sizing
- payload size control
- transformation optimization
- timeout hierarchy (client > OSB > backend)

### 14.3 Telecom real-time case
Problem: recharge API latency increased 5x during campaign.

Fix:
- reduced enrichment timeout from 3s to 800ms
- enabled cache for static lookup data
- optimized XQuery map with fewer deep node traversals

Result:
- P95 latency dropped from 2.8s to 700ms

### 14.4 Banking real-time case
Problem: salary-day transfer queue depth exceeded 300k.

Fix:
- increased JMS consumers
- tuned retry delay
- optimized backend pool and removed unnecessary callout

Result:
- queue drained and SLA restored

### 14.5 Assignment
Load test one flow and produce before/after tuning report.

---

## Chapter 15: Monitoring and L2/L3 support model

### 15.1 Monitoring sources
- WebLogic/OSB logs
- Enterprise Manager dashboards
- queue depth metrics
- SLA alerts
- centralized logs (ELK/Splunk)

### 15.2 Support responsibility model
L1:
- monitor alerts and raise incidents

L2:
- triage incidents
- identify layer and impacted services
- provide workaround if available

L3:
- root cause analysis
- permanent code/config fix
- post-incident preventive action

### 15.3 Telecom incident walkthrough
Incident: sudden recharge failures.
1. L2 confirms backend timeout spike.
2. L2 routes traffic to DR endpoint (approved runbook).
3. L3 identifies certificate chain issue on primary backend.
4. L3 coordinates cert fix and rollback to primary route.

### 15.4 Banking incident walkthrough
Incident: duplicate fund transfer notifications.
1. L2 identifies repeated redelivery for same message ID.
2. L3 adds idempotency store check.
3. poison message moved to DLQ with manual resolution SOP.

### 15.5 Assignment
Run mock war-room simulation with one telecom and one banking incident.

---

## Chapter 16: Deployment lifecycle, versioning, logging, governance

### 16.1 Deployment lifecycle
DEV -> TEST -> UAT -> PROD

Required controls:
- build reproducibility
- environment properties externalized
- smoke tests post deployment
- rollback plan

### 16.2 Versioning strategy
- use `v1`, `v2` in namespace/path
- keep backward compatibility where possible
- support version overlap window before deprecation

### 16.3 Logging strategy
Mandatory log fields:
- correlationId
- service and operation
- channel/consumer ID
- elapsed time
- status/error code

Do not log:
- passwords
- full account numbers
- full card numbers

### 16.4 Governance model
- naming conventions
- code review checklist
- reusable framework components
- release approval gates

### 16.5 Telecom real-time governance
Subscriber-domain canonical schema changes require architecture board review due impact across recharge, CRM, and analytics flows.

### 16.6 Banking real-time governance
Any transfer API schema change requires risk/compliance sign-off plus rollback rehearsal before PROD.

### 16.7 Assignment
Prepare a release checklist template for one telecom and one banking OSB deployment.

---

## Part 4 - End-to-end Real Project Blueprints

## Chapter 17: Telecom end-to-end blueprint

### 17.1 Business scope
- SIM activation
- recharge
- customer dashboard
- notification events

### 17.2 Reference architecture
```text
Mobile/Web -> API Gateway -> OSB
OSB -> CRM
OSB -> Billing
OSB -> Inventory
OSB -> Notification REST
OSB -> JMS (async events)
```

### 17.3 Key design points
- stable channel contracts
- content-based routing prepaid/postpaid
- split-join dashboard aggregation
- reliable recharge events
- SLA alerting and support dashboards

### 17.4 Typical production risks
- campaign spikes
- charging backend outages
- stale cache causing wrong offer display

### 17.5 Assignment
Design `Recharge_v1` service with error framework and DR routing.

---

## Chapter 18: Banking end-to-end blueprint

### 18.1 Business scope
- profile inquiry
- transfer pre-check
- payment status
- audit event publishing

### 18.2 Reference architecture
```text
Branch/Web/Mobile -> API Gateway -> OSB
OSB -> Core Banking
OSB -> Fraud
OSB -> AML
OSB -> Audit JMS Queue
```

### 18.3 Key design points
- strict security policies
- transformation to core schema
- high-value route to enhanced fraud
- reliable event delivery with idempotency
- compliance-grade logging

### 18.4 Typical production risks
- certificate expiry
- schema drift from core service
- duplicate processing from retries

### 18.5 Assignment
Design `FundTransferPreCheck_v1` with security, enrichment, and audit publish.

---

## Final Capstone Project

### Objective
Build a complete enterprise integration solution covering all concepts.

### Required features
- contract-first design
- message flow template
- validation + standard error framework
- transformation
- routing + dynamic route
- enrichment
- split-join
- adapter/transport mediation
- reliable JMS + DLQ
- security policies
- caching + SLA alerts
- Maven package and release notes

### Deliverables
1. OSB code and deployment package
2. contract documentation
3. error catalog
4. logging matrix
5. L2/L3 support runbook
6. RCA from one simulated incident

### Scoring
- functional completeness: 30%
- production readiness: 25%
- reliability and security: 20%
- supportability: 15%
- documentation quality: 10%

---

## Appendix A: Real-time concept mapping matrix

| Concept | Telecom real-time use | Banking real-time use |
|---|---|---|
| Contract-first | Recharge API stable across charging migrations | Payment API stable across core upgrades |
| Message flow | Correlation-driven recharge tracking | Masked account inquiry flow |
| Validation | KYC validation before CRM call | AML field validation before transfer |
| Transformation | Canonical to legacy charging schema | Branch schema to core banking schema |
| Routing | Prepaid/postpaid path selection | High-value fraud route |
| Enrichment | Subscriber profile callout | Risk profile callout |
| Split-join | Dashboard aggregation | Customer 360 aggregation |
| Adapters | SOAP to REST facade | JMS event to AML pipeline |
| Reliability | Recharge queue with DLQ | Payment event queue with idempotency |
| Security | Partner mTLS + roles | WS-Security + authz policies |
| Advanced features | cache and campaign SLA alerts | resequencing and compliance SLA alerts |

---

## Appendix B: Interview preparation set

### Beginner
1. What is the difference between Proxy and Business service?
2. Why should we validate in OSB?
3. What is DLQ?

### Intermediate
1. How do you implement enterprise error handling in OSB?
2. How do you design route failover?
3. How do you secure internal services?

### Scenario
1. Queue depth spikes to 200k. What are your first 5 actions?
2. Certificate expires in PROD. What immediate and long-term actions?
3. Backend changes schema unexpectedly. How do you isolate channel impact?

---

## Appendix C: 90-day project readiness plan

### Day 1-30
- build basic proxy/pipeline/route services
- master logs and test console

### Day 31-60
- implement shared framework (error, logging, template)
- build transformation, routing, enrichment, split-join

### Day 61-90
- run full capstone
- execute incident simulation
- present architecture and support runbook

---

## Final note
A strong OSB engineer is not only someone who can create a pipeline in JDeveloper.  
A strong engineer can also explain:
- why that pipeline exists
- how it behaves in production
- how to troubleshoot failures quickly
- how to prevent the same incident from repeating

