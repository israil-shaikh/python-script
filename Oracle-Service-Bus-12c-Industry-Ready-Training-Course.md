# Oracle Service Bus 12c Industry-Ready Training Course

## Program Goal
Prepare engineers to work as Integration Developer + Production Support (L2/L3) on real enterprise OSB 12c projects in telecom, banking, and ecommerce.

This course is practical-first and simulates internal company onboarding used by large SI and product teams.

## Recommended Duration and Delivery Model
- Total duration: 32 core hours + 24 guided lab hours + 16 project/support simulation hours
- Delivery mode: Instructor-led with daily lab checkpoints
- Batch profile: Freshers to 5 years middleware experience
- Outcome: Job-ready for development + support rotations

## Lab Environment (Used Across All Modules)
- Oracle JDeveloper 12c with Service Bus plugin
- Oracle WebLogic 12c domain: `osb_domain`
- Servers:
  - `AdminServer` (7001)
  - `osb_server1` (8001)
  - `osb_server2` (8002)
- Oracle Enterprise Manager (Fusion Middleware Control)
- SOAP UI or Postman for testing
- Git + Maven for CI/CD section
- Optional systems for realistic practice:
  - CRM mock service
  - Billing mock service
  - Inventory mock service
  - Notification REST service

---

## Foundation A: Enterprise Integration Architecture (Complete Diagram Explanation)

### A1. End-to-End Enterprise Reference Architecture
```text
Channels (Mobile/Web/Partner APIs)
            |
            v
      API Gateway/WAF
 (AuthN, Rate Limit, Threat Protection)
            |
            v
       Oracle Service Bus
 (Routing, Validation, Transform, Enrich, Mediation)
      /          |            \
     v           v             v
SOA Suite    Microservices    Legacy Systems
(BPEL/Human  (Spring/Node)    (Mainframe/Siebel/SAP)
Task/Rules)      |               |
     \           |               /
      \          v              /
       \---- JMS/DB/File/MFT ---/
                |
                v
         Monitoring Stack
 (EM, ELK/Splunk, Prometheus, Alerts)
```

Explanation:
- API Gateway handles edge concerns (security, quotas, internet exposure).
- OSB handles enterprise mediation (protocol conversion, canonical mapping, routing logic, policy enforcement).
- SOA Suite handles long-running orchestration and business process state.
- Microservices and legacy systems are producer/consumer endpoints.
- Monitoring layer supports support teams and SLA governance.

### A2. Runtime High Availability Architecture
```text
               Load Balancer
                     |
        ----------------------------
        |                          |
   osb_server1                osb_server2
   (Managed Server)           (Managed Server)
        |                          |
        ---------- JMS Cluster -----
                     |
                 DB Store
                     |
              Audit + Logs + EM
```

Why this matters in production:
- Enables failover during patching or server crash.
- Supports throughput spikes (billing cycles, campaign traffic).
- Keeps state and message durability with JMS/DB stores.

### A3. Message Flow Visualization (How to Teach Students)
Visualize an OSB pipeline as an airport security + dispatch line:
1. Receive request (check-in).
2. Validate request (security scan).
3. Transform to backend format (language translator).
4. Route to correct backend (gate assignment).
5. Handle faults (lost baggage desk).
6. Send response (boarding confirmation).

---

## Foundation B: OSB vs SOA vs API Gateway (Production Comparison)

| Area | OSB 12c | SOA Suite | API Gateway |
|---|---|---|---|
| Core purpose | Service mediation and integration bus | Process orchestration and composite workflows | Edge API management |
| Best for | Routing, transform, protocol bridging | Long-running workflows, human tasks | OAuth, throttling, API productization |
| State management | Mostly stateless mediation | Stateful orchestration possible | Stateless |
| Typical latency | Low to medium | Medium to high | Very low |
| Enterprise usage | Internal and partner integration layer | Complex business process automation | External API exposure |
| Example | CRM to Billing mediation | Loan approval process | Public mobile API endpoint |

Rule of thumb:
- Use API Gateway at the edge.
- Use OSB for mediation/integration.
- Use SOA for process orchestration.

---

# Module 1: Introducing Oracle Service Bus

## Concept
### Simple explanation
OSB is a smart middle layer that receives service calls, validates and transforms data, then sends it to the right backend system.

### Architect-level depth
OSB provides virtualized service endpoints (Proxy Services) decoupled from physical providers (Business Services). It supports message mediation patterns, transport abstraction, policy-driven security, observability, and centralized governance in a clustered runtime.

### Compare with real systems
- API Gateway: Strong at internet-facing security/rate limits; weaker for deep enterprise mediation.
- Microservices: Own business logic; OSB should mediate, not become business logic monolith.
- Middleware stack: OSB acts as integration fabric between apps, queues, files, and services.

### Real world scenarios (why this exists)
1. Telecom: Mobile app requests SIM activation; OSB routes to CRM, inventory, and billing systems with canonical mapping.
2. Banking: Branch app sends account update; OSB validates and routes to core banking and AML services.
Why: Backends change frequently; OSB avoids channel-side rewrites and centralizes integration rules.

## Architecture
Module architecture:
```text
Client -> Proxy Service (OSB) -> Pipeline -> Business Service -> Backend
```
Key components explained:
- Proxy Service: Public contract exposed to consumers.
- Pipeline/Pipeline Pair: Request and response stages.
- Business Service: Target endpoint abstraction.
- Service Account/Policy: Security and identity.

## Hands-on
Lab: Install, configure, and deploy first "HelloIntegration" flow.

Step-by-step (JDeveloper + runtime):
1. Open JDeveloper.
2. Click `File -> New -> Applications -> Service Bus Application`.
3. Name: `M01_Intro_OSB`; project: `M01_Intro_Project`.
4. Right click project -> `New -> Service Bus -> Proxy Service`.
5. Select transport `SOAP`, create WSDL-based proxy.
6. Add pipeline with one `Replace` action for static response.
7. Set response XML:
   ```xml
   <ns:HelloResponse xmlns:ns="http://training/osb/hello">
     <ns:message>Hello from OSB</ns:message>
   </ns:HelloResponse>
   ```
8. Deploy to `osb_server1`.
9. Test from Service Bus Console Test page.

Expected output:
```xml
<ns:HelloResponse xmlns:ns="http://training/osb/hello">
  <ns:message>Hello from OSB</ns:message>
</ns:HelloResponse>
```

Test request:
```xml
<ns:HelloRequest xmlns:ns="http://training/osb/hello">
  <ns:name>Ravi</ns:name>
</ns:HelloRequest>
```

## Debugging
Common errors:
- Endpoint not active after deployment.
- WSDL import path incorrect.
- `BEA-382000` style pipeline runtime errors.

Log locations:
- `$DOMAIN_HOME/servers/osb_server1/logs/osb_server1.log`
- `$DOMAIN_HOME/servers/AdminServer/logs/AdminServer.log`
- EM -> Service Bus -> Diagnostics -> Message Reports

Troubleshooting in WebLogic:
1. Verify server state is `RUNNING`.
2. Check deployment state in Console.
3. Re-test endpoint via Test Console.
4. Inspect fault and call stack in logs.

L2/L3 handling:
- L2 validates availability, recent deployment, and basic endpoint health.
- L3 inspects pipeline config/WSDL contracts and fixes artifact issues.

## Interview
Beginner:
1. What is a Proxy Service in OSB?
2. Difference between Proxy Service and Business Service?
3. Why use OSB in enterprise architecture?

Intermediate:
1. Explain service virtualization in OSB.
2. How does transport abstraction help migration projects?
3. What governance controls are typically implemented in OSB?

Scenario-based:
1. Mobile app should not change when backend endpoint changes. How would OSB help?
2. You need central policy enforcement across 30 services. Where and how would you implement it?

## Trainer Notes
- Say: "OSB is the airport hub; flights change, but passengers still use one terminal."
- Emphasize: Keep business logic in backend/SOA; keep OSB focused on mediation.

## Assignment
Create two proxy services (`HelloCustomer`, `HelloPartner`) using one shared business service. Add environment-dependent endpoint variables for DEV and TEST.

---

# Module 2: Getting Started with Service Bus Applications

## Concept
### Simple explanation
WSDL defines service contract, XSD defines data structure, and OSB components use these to build reliable integrations.

### Architect-level depth
Contract-first design in OSB ensures interface stability and backward compatibility. Service Bus resources include WSDL, XSD, Proxy Service, Business Service, pipelines, alert destinations, and shared transformations. Proper foldering and naming convention are critical for maintainability.

### Compare with real systems
- API Gateway often imports OpenAPI; OSB often starts from WSDL/XSD for enterprise SOAP-heavy ecosystems.
- Microservices can evolve contracts independently; OSB introduces canonical schemas to reduce contract sprawl.
- Middleware best practice: separate interface artifacts from runtime policy and routing configuration.

### Real world scenarios (why this exists)
1. Ecommerce: Order service contract must remain stable while OMS backend changes vendors.
2. Banking: Payment contract version must remain compliant for 7+ years audit.
Why this feature exists in production: Stable contracts prevent downstream outages and reduce release coordination cost across many consuming systems.

## Architecture
Recommended project structure:
```text
/resources/common/xsd
/resources/common/wsdl
/proxy/customer
/business/crm
/pipeline/customer
/config/env
```

Design principles:
- Separate shared artifacts.
- Keep one canonical schema per domain aggregate.
- Prefix naming with domain and version (for example, `TELCO.Customer.v1`).

## Hands-on
Lab: Build a contract-first customer lookup service.

Steps:
1. `File -> New -> From Gallery -> XML -> XML Schema` create `CustomerCanonical.xsd`.
2. Define elements: `customerId`, `msisdn`, `status`.
3. Create WSDL `CustomerLookupService_v1.wsdl` based on XSD.
4. Create Proxy Service from WSDL.
5. Create Business Service (mock endpoint URL).
6. Wire Proxy -> Pipeline -> Route to Business.
7. Use Test Console with sample SOAP request.

Request:
```xml
<cus:getCustomerRequest xmlns:cus="http://training/telco/customer/v1">
  <cus:customerId>C12345</cus:customerId>
</cus:getCustomerRequest>
```

Response:
```xml
<cus:getCustomerResponse xmlns:cus="http://training/telco/customer/v1">
  <cus:customerId>C12345</cus:customerId>
  <cus:msisdn>919810001111</cus:msisdn>
  <cus:status>ACTIVE</cus:status>
</cus:getCustomerResponse>
```

Expected output:
- Proxy validates request using XSD and routes to business endpoint.

## Debugging
Common errors:
- XSD target namespace mismatch.
- SOAP action mismatch.
- Invalid WSDL port binding selected.

Logs:
- Managed server logs for parser errors.
- EM message reports for payload-level diagnostics.

WebLogic troubleshooting path:
1. Verify deployment state and imported resources in Console.
2. Validate WSDL/XSD accessibility from deployed artifact references.
3. Re-run request in Test Console with payload tracing enabled.

L2/L3:
- L2 checks if issue is malformed request or endpoint downtime.
- L3 inspects WSDL/XSD compatibility and redeploys corrected artifact.

## Interview
Beginner:
1. What is WSDL?
2. Why is XSD validation useful?
3. What is canonical model?

Intermediate:
1. Contract-first vs code-first in integration?
2. Namespace versioning strategy in WSDL?
3. What issues occur if consumers hardcode SOAPAction?

Scenario-based:
1. One backend changes field from `custId` to `subscriberId`. How do you avoid consumer impact?
2. Two channels need same data but different formats. How do you design contracts?

## Trainer Notes
- Analogy: WSDL is "service legal agreement"; XSD is "data grammar."
- Stress real project habit: never build pipelines before contract is reviewed.

## Assignment
Design `AccountBalance_v1` service contract and implement OSB proxy/business skeleton using proper folder standards and naming conventions.

---

# Module 3: Basics of Message Flow

## Concept
### Simple explanation
Message flow is the sequence of steps OSB performs on request and response.

### Architect-level depth
OSB pipeline stages operate on context variables (`$body`, `$header`, `$inbound`, `$outbound`, `$fault`). Pipeline templates standardize patterns (validation, transform, route, error handling). Deterministic flow design improves predictability and operability.

### Compare with real systems
- API Gateway policy chains are similar but less rich for deep mediation.
- Microservice handlers can perform similar logic but duplicate effort across services.
- ESB model centralizes common flow policies.

### Real world scenarios (why this exists)
1. Telecom recharge request: apply validation, fraud-check callout, then route.
2. Banking transfer inquiry: add correlation ID, mask PII in logs, route to core API.
Why this feature exists in production: Standardized message flow reduces ambiguity, speeds troubleshooting, and keeps behavior consistent across many services.

## Architecture
```text
Request Pipeline:
  Stage1 Validate -> Stage2 Enrich Headers -> Stage3 Transform -> Stage4 Route
Response Pipeline:
  Stage1 Normalize response -> Stage2 Audit metadata
Error Pipeline:
  Capture fault -> map to standard error -> raise alert
```

## Hands-on
Lab: Build pipeline with context variable inspection.

Steps:
1. Open module project and create pipeline pair.
2. Add `Log` action to print `$body`.
3. Add `Assign` action to set custom variable `varCorrelationId`.
4. Set value using XPath concat with timestamp.
5. Add `Replace` to inject correlation ID in response header.
6. Deploy and test.

Sample request:
```xml
<tel:rechargeRequest xmlns:tel="http://training/telco/recharge/v1">
  <tel:msisdn>919810001111</tel:msisdn>
  <tel:amount>100</tel:amount>
</tel:rechargeRequest>
```

Sample response:
```xml
<tel:rechargeResponse xmlns:tel="http://training/telco/recharge/v1">
  <tel:status>SUCCESS</tel:status>
  <tel:correlationId>CORR-20260223-001</tel:correlationId>
</tel:rechargeResponse>
```

Expected output:
- Correlation ID appears in response.
- Logs show request/response checkpoints.

## Debugging
Common errors:
- Variable not initialized before use.
- XPath expression returns empty node set.
- Wrong message context (header vs body).

Logs and tools:
- Server logs for pipeline expression errors.
- Test Console variable trace.
- EM report snapshots for stage-level tracking.

WebLogic troubleshooting path:
1. Trace request through pipeline stages in message reports.
2. Validate variable values at each stage where transformation/routing occurs.
3. Check managed server logs for XPath/XQuery runtime expression failures.

L2/L3:
- L2 correlates failed transaction ID and extracts payload.
- L3 reproduces with same payload and fixes pipeline expression.

## Interview
Beginner:
1. What are context variables in OSB?
2. Difference between request and response pipeline?
3. Why use pipeline templates?

Intermediate:
1. When to use Assign vs Replace?
2. How do you design correlation IDs?
3. How do you avoid over-logging sensitive data?

Scenario-based:
1. Response intermittently missing field after enrichment. What debug approach would you take?
2. Multiple teams reuse same pattern. How do you standardize flow behavior?

## Trainer Notes
- Analogy: Pipeline is an assembly line; each station does one clear task.
- Teach "single responsibility per stage" to reduce incident MTTR.

## Assignment
Build a standardized pipeline template with stages: validate, correlation ID, route, standard response mapping, and error branch.

---

# Module 4: Validating Messages and Error Handling

## Concept
### Simple explanation
Validation checks if incoming data is correct. Error handling ensures failures return controlled responses, not raw stack traces.

### Architect-level depth
Validation occurs at schema and business-rule levels. OSB fault handling must classify errors (client/business/system/transient), map them to standard error schema, and integrate with monitoring/alerting. This enables SLA tracking and predictable consumer behavior.

### Compare with real systems
- API Gateways validate basic request format.
- OSB can validate deeper XML structures and route to custom fault pipelines.
- Microservices may validate internally, but centralized pre-validation in OSB reduces backend noise.

### Real world scenarios (why this exists)
1. Banking: Reject transfer request when mandatory AML fields are missing.
2. Ecommerce: Return proper business error for out-of-stock instead of HTTP 500.
Why this feature exists in production: Controlled validation and fault mapping reduce incident noise and provide predictable behavior for consumers and support teams.

## Architecture
Standard enterprise error model:
```text
Error Categories:
  VAL-4XX (validation/client)
  BUS-4XX (business rule)
  SYS-5XX (technical/system)
  INT-5XX (integration timeout/downstream)

Error Payload:
  errorCode, errorMessage, correlationId, sourceSystem, timestamp
```

## Hands-on
Lab: Add XSD validation and centralized fault mapping.

Steps:
1. In pipeline request stage, add `Validate` action using canonical XSD.
2. Add `Error Handler` in pipeline pair.
3. In error handler, use `Assign` to set standardized error fields.
4. Use `Reply with Failure` with mapped error payload.
5. Add `Alert` action for `SYS-5XX`.
6. Deploy and execute invalid request test.

Invalid request:
```xml
<pay:transferRequest xmlns:pay="http://training/bank/transfer/v1">
  <pay:fromAccount>123</pay:fromAccount>
  <!-- missing toAccount -->
  <pay:amount>5000</pay:amount>
</pay:transferRequest>
```

Error response:
```xml
<err:errorResponse xmlns:err="http://training/common/error/v1">
  <err:errorCode>VAL-4001</err:errorCode>
  <err:errorMessage>toAccount is mandatory</err:errorMessage>
  <err:correlationId>CORR-20260223-021</err:correlationId>
</err:errorResponse>
```

## Debugging
Common errors:
- Validate action points to wrong schema.
- Catch-all error handler hides specific fault details.
- Fault handler itself throws transform exception.

Logs:
- `osb_server*.log` for fault stack and validation message.
- EM alert dashboard for SLA/failure spikes.

WebLogic troubleshooting path:
1. Identify fault category from standardized error code.
2. Validate schema and fault handler bindings in deployed configuration.
3. Inspect exception chain to isolate business vs technical failure origin.

L2/L3:
- L2 classifies incident as client issue vs platform issue using error code family.
- L3 updates fault policy, retry logic, or mappings and provides RCA.

## Interview
Beginner:
1. Why validate at ESB layer?
2. What is fault handler in OSB?
3. Why use standard error schema?

Intermediate:
1. How do you separate business fault vs system fault?
2. What information should never be returned in fault payload?
3. How do alerts link to SLA tracking?

Scenario-based:
1. Spike in `SYS-5002 timeout` faults after release. How do you triage?
2. Consumer says they receive generic error for all cases. What design issue likely exists?

## Trainer Notes
- Analogy: Validation is airport document check; fault handling is customer help desk workflow.
- Teach that good error design is a support cost reduction tool.

## Assignment
Implement reusable error handling sub-flow and enforce standardized error codes across three services.

---

# Module 5: Transforming Messages

## Concept
### Simple explanation
Transformation changes message format so one system can understand another.

### Architect-level depth
OSB supports XPath, XSLT, XQuery, and nXSD for non-XML translation. Canonical model transformations reduce N-to-N mapping complexity. Use streaming-friendly mappings and avoid unnecessary deep copies for performance.

### Compare with real systems
- API Gateway transformations are usually lightweight.
- OSB transformations are richer for enterprise B2B/B2E mappings.
- Microservices may map DTOs locally, but centralized mapping in OSB keeps contracts stable.

### Real world scenarios (why this exists)
1. Telecom: CRM SOAP XML request transformed into billing REST JSON payload.
2. Banking: SWIFT-like flat file converted to canonical XML via nXSD.
Why this feature exists in production: Transformation allows systems with incompatible data contracts to interoperate without rewriting core applications.

## Architecture
```text
Consumer Canonical XML
      |
      v
  XSLT/XQuery Map
      |
      v
Provider Native Format (XML/JSON/CSV via nXSD)
```

Mapping governance:
- Maintain mapping artifacts in versioned shared folder.
- Peer review all mapping changes with sample payload diff.

## Hands-on
Lab: XML-to-XML and non-XML conversion.

Steps:
1. Create source XSD `OrderCanonical.xsd`.
2. Create target XSD `OMSOrder.xsd`.
3. Right click project -> `New -> XSL Map`.
4. Use mapper to map fields and default values.
5. Add pipeline `Replace` with XSLT transform.
6. For nXSD: `New -> Native Format Builder`, define CSV layout.
7. Add nXSD translate action for CSV-to-XML conversion.
8. Test with sample payloads.

Source request:
```xml
<ord:createOrderRequest xmlns:ord="http://training/ecom/order/v1">
  <ord:orderId>O1001</ord:orderId>
  <ord:customerId>C900</ord:customerId>
  <ord:amount>1299.00</ord:amount>
</ord:createOrderRequest>
```

Target response:
```xml
<oms:submitOrder xmlns:oms="http://training/oms/order/v1">
  <oms:id>O1001</oms:id>
  <oms:custRef>C900</oms:custRef>
  <oms:total>1299.00</oms:total>
</oms:submitOrder>
```

Expected output:
- Correct mapped payload and nXSD conversion result.

## Debugging
Common errors:
- Namespace mismatch in XSLT/XQuery.
- nXSD delimiter configuration wrong.
- XPath references optional nodes incorrectly.

Logs:
- XQuery/XSLT evaluation errors in managed server logs.
- Test Console payload compare for before/after transform.

WebLogic troubleshooting path:
1. Confirm mapper artifact is deployed and referenced correctly.
2. Validate namespaces and XPath expressions against runtime payload.
3. Replay failing payload in test console to isolate transformation stage.

L2/L3:
- L2 collects failing input payload and timestamp.
- L3 reproduces transform with local mapper test and patches namespace/path issues.

## Interview
Beginner:
1. What is XSLT used for?
2. Difference between XQuery and XPath?
3. What is nXSD?

Intermediate:
1. Canonical model benefits and drawbacks?
2. How to optimize heavy transformations?
3. When do you choose XQuery over XSLT?

Scenario-based:
1. Mapping works in lower env but fails in PROD for specific payloads. What checks?
2. CSV ingestion creates wrong field shifts after vendor change. How do you design resilient nXSD?

## Trainer Notes
- Analogy: Transformation is language translation between departments.
- Show one bad mapping example and explain support pain.

## Assignment
Implement dual transformation flow: incoming XML to backend JSON-compatible XML schema and outbound normalization back to canonical response.

---

# Module 6: Routing Messages

## Concept
### Simple explanation
Routing decides which backend should receive a message.

### Architect-level depth
Content-based routing evaluates payload/header attributes and routes dynamically to provider endpoints. Dynamic routing can leverage service registry/config tables, enabling controlled blue/green and active/passive switching.

### Compare with real systems
- API Gateway routes mostly by URL and simple header predicates.
- OSB supports rich content-based and dynamic runtime routing.
- Microservices can route internally but that spreads routing logic across services.

### Real world scenarios (why this exists)
1. Banking: Route high-value payments to premium fraud engine.
2. Telecom: Route prepaid vs postpaid recharge requests to separate charging systems.
Why this feature exists in production: Routing isolates consumers from backend complexity and supports gradual migration, failover, and policy-based traffic steering.

## Architecture
```text
Inbound Request
   |
   v
Route Node (if/else or routing table)
  |            |
  v            v
BS_Prepaid   BS_Postpaid
```

Dynamic route pattern:
- Determine endpoint from environment config service.
- Fallback endpoint on temporary failure.

## Hands-on
Lab: Implement content-based and dynamic routing.

Steps:
1. Create two Business Services: `BS_PrepaidRecharge`, `BS_PostpaidRecharge`.
2. In request pipeline add `Branch` action:
   - If `planType='PREPAID'` route to prepaid service.
   - Else route to postpaid service.
3. For dynamic routing, create route URI variable from lookup table.
4. Configure Route node to use dynamic URI.
5. Deploy and test with both payload types.

Request PREPAID:
```xml
<tel:rechargeRequest xmlns:tel="http://training/telco/recharge/v1">
  <tel:msisdn>919810001111</tel:msisdn>
  <tel:planType>PREPAID</tel:planType>
  <tel:amount>50</tel:amount>
</tel:rechargeRequest>
```

Expected response:
```xml
<tel:rechargeResponse xmlns:tel="http://training/telco/recharge/v1">
  <tel:status>SUCCESS</tel:status>
  <tel:processor>PREPAID_ENGINE</tel:processor>
</tel:rechargeResponse>
```

## Debugging
Common errors:
- Branch XPath condition incorrect.
- Dynamic URI malformed or null.
- Unreachable target endpoint.

Logs:
- Route node error stack and endpoint URL in logs.
- EM business service availability and response time charts.

WebLogic troubleshooting path:
1. Inspect branch conditions and evaluate them with live payload.
2. Confirm target business service endpoint health and credentials.
3. Validate dynamic URI lookup source and fallback route behavior.

L2/L3:
- L2 checks endpoint health and identifies branch path taken.
- L3 reviews routing conditions/config source and applies hotfix.

## Interview
Beginner:
1. What is content-based routing?
2. What is dynamic routing?
3. Where do route decisions usually come from?

Intermediate:
1. How do you prevent route logic from becoming unmanageable?
2. How would you implement feature toggle routing in OSB?
3. How do you test routing rules safely?

Scenario-based:
1. 10 percent traffic must go to new backend for pilot. How do you design this?
2. Backend A down; route automatically to backend B without consumer impact. Explain approach.

## Trainer Notes
- Analogy: Routing is traffic control in a city; lanes change based on vehicle type.
- Highlight governance: route rules must be externally configurable where possible.

## Assignment
Build route rules for three customer tiers (retail, SME, enterprise) and produce route decision logs with correlation IDs.

---

# Module 7: Enriching Messages

## Concept
### Simple explanation
Enrichment means adding extra data to a message before sending it onward.

### Architect-level depth
OSB enrichment uses service callouts (sync external data fetch) and Java callouts (custom logic). Architects must design for latency budgets, callout retries, timeout controls, and fallback behavior to prevent cascading failures.

### Compare with real systems
- API Gateways can enrich from token claims or lightweight metadata.
- OSB can perform deeper enterprise lookups.
- Microservices enrichment is possible but may duplicate logic in multiple services.

### Real world scenarios (why this exists)
1. Ecommerce: Before order placement, enrich with loyalty tier and fraud score.
2. Telecom: Add circle/region details from subscriber profile service.
Why this feature exists in production: Enrichment centralizes cross-domain lookup logic so downstream systems receive complete context with minimal coupling.

## Architecture
```text
Inbound -> Validate -> Service Callout(Profile) -> Java Callout(masking utility) -> Route
```

Design rules:
- Keep callout timeout low.
- Use fallback defaults for non-critical enrichment.
- Mark critical vs optional enrichment fields.

## Hands-on
Lab: Add profile enrichment using Service Callout.

Steps:
1. Create Business Service `BS_ProfileLookup`.
2. In request pipeline, add `Service Callout`.
3. Build callout request from incoming customer ID.
4. Store callout response in variable `varProfile`.
5. Use `Assign/Replace` to merge loyalty tier into main request.
6. Add optional Java Callout for custom hash generation.
7. Deploy and test.

Input:
```xml
<eco:createOrderRequest xmlns:eco="http://training/ecom/order/v1">
  <eco:customerId>C900</eco:customerId>
  <eco:orderAmount>1299.00</eco:orderAmount>
</eco:createOrderRequest>
```

Enriched output to backend:
```xml
<eco:backendOrderRequest xmlns:eco="http://training/ecom/order/backend/v1">
  <eco:customerId>C900</eco:customerId>
  <eco:orderAmount>1299.00</eco:orderAmount>
  <eco:loyaltyTier>GOLD</eco:loyaltyTier>
</eco:backendOrderRequest>
```

## Debugging
Common errors:
- Service callout endpoint timeout.
- Null variable when callout fails.
- Java callout classpath/deployment issue.

Logs:
- Timeout and transport errors in `osb_server*.log`.
- Java exceptions from callout class stack trace.

WebLogic troubleshooting path:
1. Check downstream enrichment service latency/availability metrics.
2. Verify callout variable assignment and null-handling paths.
3. Confirm Java callout class loading and dependency packaging.

L2/L3:
- L2 confirms downstream profile service SLA.
- L3 tunes timeout/retry and implements fallback value strategy.

## Interview
Beginner:
1. What is service callout?
2. Difference between route and callout?
3. Why do enrichment in OSB?

Intermediate:
1. How do you design enrichment without increasing latency too much?
2. When do you use Java callout vs XQuery?
3. How do you avoid callout cascading failures?

Scenario-based:
1. Optional enrichment service is down. Should transaction fail? Explain decision model.
2. Callout latency increased from 50ms to 800ms. What immediate and long-term actions?

## Trainer Notes
- Analogy: Enrichment is attaching customer profile to a support ticket before assigning.
- Emphasize timeout budgets and bulkhead thinking.

## Assignment
Implement critical and optional enrichment branches with fallback defaults and separate monitoring counters.

---

# Module 8: Processing Messages with Concurrent Calls (Split-Join)

## Concept
### Simple explanation
Split-Join allows OSB to call multiple services in parallel and combine results.

### Architect-level depth
Split-join pattern is used for fan-out/fan-in orchestration with bounded parallelism. It improves response time but requires careful handling of partial failures, joins, timeout aggregation, and compensation/fallback logic.

### Compare with real systems
- API Gateway typically does lightweight aggregation only.
- SOA Suite handles long process orchestration better.
- OSB split-join is ideal for short-lived parallel integration calls.

### Real world scenarios (why this exists)
1. Telecom self-care dashboard aggregates balance, offers, usage in one response.
2. Banking customer 360 fetches profile, account summary, card status concurrently.
Why this feature exists in production: Parallel aggregation improves user response time while keeping backend services independently scalable.

## Architecture
```text
Request
  |
Split
 |--- Call A (Balance)
 |--- Call B (Offers)
 |--- Call C (Usage)
  |
Join + Merge
  |
Response
```

## Hands-on
Lab: Build parallel aggregator service.

Steps:
1. Create split-join resource in JDeveloper (`New -> Service Bus -> Split-Join`).
2. Define three parallel branches with business services.
3. Configure per-branch timeout (for example 2s).
4. Add join activity to build final response.
5. Handle one branch failure with default value.
6. Wire proxy pipeline to invoke split-join.
7. Deploy and test.

Request:
```xml
<tel:dashboardRequest xmlns:tel="http://training/telco/dashboard/v1">
  <tel:msisdn>919810001111</tel:msisdn>
</tel:dashboardRequest>
```

Response:
```xml
<tel:dashboardResponse xmlns:tel="http://training/telco/dashboard/v1">
  <tel:balance>245.50</tel:balance>
  <tel:offerCount>3</tel:offerCount>
  <tel:dataUsageMB>1024</tel:dataUsageMB>
</tel:dashboardResponse>
```

## Debugging
Common errors:
- Join mapping missing one branch result.
- One slow backend causing global timeout.
- Thread pool saturation in peak traffic.

Logs:
- Split-join activity failures in managed server logs.
- WLDF/EM thread and stuck thread alerts.

WebLogic troubleshooting path:
1. Identify slow/failing branch from split-join execution trace.
2. Validate work manager/thread pool utilization during peak load.
3. Tune timeout and fallback strategy per branch criticality.

L2/L3:
- L2 detects branch timeout pattern and checks backend health.
- L3 tunes work manager/thread constraints and split-join design.

## Interview
Beginner:
1. What is split-join?
2. Why use parallel calls?
3. What is fan-in?

Intermediate:
1. How do you handle partial response in aggregation?
2. What is timeout budgeting in split-join?
3. How to protect OSB from backend slowness in parallel pattern?

Scenario-based:
1. Aggregator latency doubled after adding fourth branch. How do you optimize?
2. One branch fails 20 percent of time but business wants response anyway. Design approach?

## Trainer Notes
- Analogy: One manager asks three teams in parallel and combines updates in one report.
- Teach "parallelism helps latency, but increases operational complexity."

## Assignment
Develop customer 360 split-join with three mandatory and one optional branch, including partial-success response contract.

---

# Module 9: Adapters and Transports

## Concept
### Simple explanation
Transports and adapters let OSB communicate through HTTP, JMS, files, DB, and SOA-direct channels.

### Architect-level depth
JCA adapters abstract integration with enterprise resources (DB, JMS, AQ, file, FTP). SOA-Direct enables optimized internal invocation between OSB and SOA composites. REST binding enables protocol facade patterns (SOAP-to-REST mediation).

### Compare with real systems
- API Gateway is mainly HTTP/HTTPS.
- OSB supports mixed transport integration in legacy enterprises.
- Microservices often avoid legacy transports; OSB bridges those gaps.

### Real world scenarios (why this exists)
1. Banking: Consume MQ/JMS event and publish normalized SOAP service.
2. Ecommerce: Expose old SOAP order status service as REST API for mobile app.
Why this feature exists in production: Transport/adaptor flexibility lets enterprises modernize channels while preserving legacy investments.

## Architecture
```text
REST Client -> OSB REST Proxy -> Transform -> SOAP Business Service -> Legacy SOAP
JMS Queue  -> OSB JMS Proxy  -> Validate  -> Route -> DB Adapter
```

## Hands-on
Lab: Expose SOAP backend as REST in OSB.

Steps:
1. Create SOAP Business Service pointing to legacy SOAP WSDL.
2. Create REST Proxy Service (`New -> REST`).
3. Define resource path: `/orders/{orderId}` and method `GET`.
4. Map path param to SOAP request body.
5. Transform SOAP response to JSON-like XML schema for REST output.
6. Set media type and HTTP status mapping.
7. Deploy and test in Postman.

REST request:
```http
GET /orders/O1001
```

REST response:
```json
{
  "orderId": "O1001",
  "status": "SHIPPED",
  "eta": "2026-02-25"
}
```

## Debugging
Common errors:
- REST binding operation not matched.
- Content-type mismatch (`application/json` vs `text/xml`).
- Adapter connection factory not targeted correctly.

Logs:
- Transport and adapter stack traces in managed server logs.
- Adapter-specific logs (if enabled) under domain diagnostics.

WebLogic troubleshooting path:
1. Verify transport/adaptor resource targeting and JNDI bindings.
2. Confirm content-type and binding operation mapping at runtime.
3. Re-test endpoint through proxy test console and external client tool.

L2/L3:
- L2 validates endpoint and adapter JNDI availability.
- L3 fixes transport config, adapter plans, or message mapping for media types.

## Interview
Beginner:
1. What is JCA adapter?
2. What is SOA-Direct transport?
3. Why expose SOAP as REST?

Intermediate:
1. How do you design REST facade over SOAP safely?
2. Key concerns in JMS transport configuration?
3. What are adapter deployment dependencies?

Scenario-based:
1. REST endpoint returns 415 after release. What likely changed?
2. JMS messages accumulating rapidly. How do you triage and recover?

## Trainer Notes
- Analogy: Adapters are electrical plug converters for different countries.
- Stress protocol decoupling as a long-term modernization strategy.

## Assignment
Create one REST facade over SOAP and one JMS inbound flow writing to mock DB service, with error queue routing for failed messages.

---

# Module 10: Reliable Messaging

## Concept
### Simple explanation
Reliable messaging ensures messages are delivered even if systems temporarily fail.

### Architect-level depth
Reliable patterns in OSB leverage QoS choices (best effort, exactly-once where applicable), JMS persistence, retry policies, redelivery delays, and dead-letter queues. Idempotency keys and duplicate detection are essential for financial/charging transactions.

### Compare with real systems
- API Gateway usually offers request retries, not full enterprise reliability guarantees.
- OSB + JMS provides durable async integration.
- Microservices require explicit messaging frameworks for similar guarantees.

### Real world scenarios (why this exists)
1. Telecom prepaid charging event must not be lost during node restart.
2. Banking transaction notification must be delivered at least once and reconciled.
Why this feature exists in production: Reliability controls protect revenue and compliance-critical transactions during outages and retries.

## Architecture
```text
Producer -> OSB Proxy -> JMS Queue (persistent) -> OSB Consumer -> Backend
                        |
                        v
                   DLQ on retries exhausted
```

## Hands-on
Lab: Configure reliable JMS-based flow.

Steps:
1. Create JMS server, module, queue, and connection factory in WebLogic Console.
2. Configure persistent store (file or JDBC store).
3. Create OSB JMS Proxy for inbound queue.
4. Configure business service route and retry policy.
5. Set redelivery limit and DLQ.
6. Simulate backend downtime and observe retry behavior.
7. Recover backend and verify consumption.

Sample message payload:
```xml
<txn:chargeEvent xmlns:txn="http://training/telco/charge/v1">
  <txn:eventId>E10001</txn:eventId>
  <txn:msisdn>919810001111</txn:msisdn>
  <txn:amount>20</txn:amount>
</txn:chargeEvent>
```

Sample acknowledgment response:
```xml
<txn:chargeAck xmlns:txn="http://training/telco/charge/v1">
  <txn:eventId>E10001</txn:eventId>
  <txn:status>ACCEPTED</txn:status>
</txn:chargeAck>
```

Expected output:
- Message eventually delivered or moved to DLQ with full metadata.

## Debugging
Common errors:
- JMS destination not targeted to managed server.
- Transaction rollback loop due to unhandled exception.
- DLQ growth without alerting.

Logs:
- WebLogic JMS logs and managed server logs.
- EM JMS destination metrics (current depth, consumers, pending).

WebLogic troubleshooting path:
1. Inspect queue depth, consumer count, and redelivery metrics in Console/EM.
2. Validate JMS server targeting, persistent store health, and DLQ settings.
3. Trace failing message ID through retries to detect poison message patterns.

L2/L3:
- L2 monitors queue depth and redelivery counters; raises incident on threshold breach.
- L3 fixes poison-message handling, idempotency checks, or transaction boundaries.

## Interview
Beginner:
1. What is QoS in messaging?
2. What is DLQ?
3. Why persistent messages?

Intermediate:
1. At-least-once vs exactly-once in practical enterprise systems?
2. How do retries and backoff affect throughput?
3. Why idempotency matters in reliable messaging?

Scenario-based:
1. Queue depth spikes to 200k during billing run. How do you respond?
2. Duplicate charge complaint after retry. What design controls should exist?

## Trainer Notes
- Analogy: Registered courier with proof of delivery and return-to-sender.
- Teach reliability with business risk framing (revenue leakage, compliance).

## Assignment
Implement JMS reliable pattern with retry, DLQ, and idempotency key validation for charge events.

---

# Module 11: Service Bus Security

## Concept
### Simple explanation
Security in OSB controls who can call services and how data is protected.

### Architect-level depth
Security combines transport-level controls (TLS/mTLS), message-level policies (WS-Security via OWSM), identity propagation, authorization policies, and service accounts. Security must align with enterprise IAM and least-privilege model.

### Compare with real systems
- API Gateway handles token validation at the edge.
- OSB enforces internal trust boundaries and backend identity mapping.
- Microservices also enforce auth, but OSB centralizes integration policy controls.

### Real world scenarios (why this exists)
1. Banking: Encrypt and sign payment payload with WS-Security.
2. Telecom partner API: mTLS + IP whitelist + role-based authorization.
Why this feature exists in production: Strong policy enforcement prevents unauthorized access, fraud exposure, and regulatory non-compliance.

## Architecture
```text
Client --TLS--> OSB Proxy --Policy Check--> Pipeline --Service Account--> Backend
                   |                                |
                   +---- OWSM / AuthZ ------------+
```

## Hands-on
Lab: Apply OWSM policy and access control.

Steps:
1. In Enterprise Manager, navigate to service endpoint policy configuration.
2. Attach policy (example style): username token or message protection policy.
3. In OSB, configure service account credentials for business service.
4. Add role-based access policy in WebLogic security realm.
5. Deploy and test:
   - Valid credentials request
   - Invalid credentials request

Valid request response:
```xml
<sec:status xmlns:sec="http://training/common/security/v1">AUTHORIZED</sec:status>
```

Invalid request expected fault:
```xml
<err:errorResponse xmlns:err="http://training/common/error/v1">
  <err:errorCode>SEC-401</err:errorCode>
  <err:errorMessage>Authentication failed</err:errorMessage>
</err:errorResponse>
```

## Debugging
Common errors:
- Policy attached to wrong endpoint.
- Keystore/truststore alias mismatch.
- Expired certificates.

Logs:
- WebLogic security logs + managed server logs.
- OWSM diagnostics in EM for policy enforcement failures.

WebLogic troubleshooting path:
1. Verify keystore/truststore configuration and certificate validity.
2. Check policy attachment scope on proxy/business endpoints.
3. Trace authentication and authorization decisions in security logs.

L2/L3:
- L2 validates cert validity, endpoint reachability, and auth failure rate.
- L3 performs certificate rollover, policy correction, principal mapping fixes.

## Interview
Beginner:
1. Difference between authentication and authorization?
2. What is OWSM?
3. Why use service accounts?

Intermediate:
1. Transport security vs message security?
2. How do you design certificate rollover with no downtime?
3. What is identity propagation in integration?

Scenario-based:
1. Partner calls started failing after cert rotation. What checks first?
2. Security audit found over-privileged service account. How do you remediate?

## Trainer Notes
- Analogy: Building access card + vault signature for sensitive transactions.
- Reinforce: security controls are design-time + run-time responsibilities.

## Assignment
Secure one high-value transfer service with policy, role-based access, and mutual TLS in lower environment with documented test evidence.

---

# Module 12: Advanced Topics

## Concept
### Simple explanation
Advanced OSB features improve performance, governance, and delivery maturity.

### Architect-level depth
This includes result caching, SLA alerts, MFT integration, message resequencing, and CI with Maven. Mature teams combine these to achieve predictable performance, proactive incident response, and reliable release automation.

### Compare with real systems
- API Gateway has caching/throttling mainly for edge APIs.
- OSB caching is useful for backend lookup optimization.
- CI/CD and observability practices are common across middleware and microservices teams.

### Real world scenarios (why this exists)
1. Telecom: Cache circle metadata to reduce profile service calls during campaign spikes.
2. Banking: Use SLA alerts to detect payment service degradation before outage.
Why this feature exists in production: Advanced controls improve resilience, reduce costs, and enable proactive operations before incidents become outages.

## Architecture
```text
Proxy -> Cache Check -> Route -> Backend
          | miss
          v
       Store result (TTL)

SLA Monitor -> Alert Destination -> NOC/Support Ticket
CI Pipeline -> Maven Build -> Deploy to DEV/TEST/UAT/PROD
```

## Hands-on
Lab A: Service Result Caching
1. Open Business Service configuration.
2. Enable result caching with TTL (for example 120 seconds).
3. Define cache key using request fields.
4. Deploy and execute repeated calls.
5. Compare response times (first call vs cached calls).

Lab B: SLA Alert
1. Configure SLA rule for response time > 1500 ms.
2. Add alert destination (email/JMS).
3. Simulate latency and verify alert generation.

Lab C: Maven CI
1. Create OSB config project in source control.
2. Define Maven `pom.xml` for packaging.
3. Run `mvn clean package`.
4. Deploy artifact using pipeline script.

Test request:
```xml
<ref:getCircleRequest xmlns:ref="http://training/telco/reference/v1">
  <ref:msisdn>919810001111</ref:msisdn>
</ref:getCircleRequest>
```

Sample response:
```xml
<ref:getCircleResponse xmlns:ref="http://training/telco/reference/v1">
  <ref:circle>DELHI</ref:circle>
  <ref:networkType>4G</ref:networkType>
</ref:getCircleResponse>
```

Expected output:
- First call from backend, second call from cache.
- SLA alert triggered when threshold breached.
- Build artifact generated successfully.

## Debugging
Common errors:
- Cache key too broad causing wrong response reuse.
- Alert storms due to poorly chosen thresholds.
- Maven build fails due to environment-specific references.

Logs:
- OSB logs for cache and SLA events.
- CI logs (Jenkins/GitHub Actions/other runner).
- EM for runtime policy counters.

WebLogic troubleshooting path:
1. Validate cache hit/miss behavior with repeated request and key inspection.
2. Check SLA rule thresholds and alert destination connectivity.
3. Verify environment property resolution during CI-based deployment.

L2/L3:
- L2 tunes alert thresholds and verifies incident routing.
- L3 redesigns cache key strategy, cleans config drift, and stabilizes CI pipeline.

## Interview
Beginner:
1. What is result caching?
2. Why configure SLA alerts?
3. Why Maven in middleware projects?

Intermediate:
1. How do you choose cache TTL?
2. What is message resequencing and when needed?
3. How do you avoid false-positive alerts?

Scenario-based:
1. Cache caused stale balance display. How do you redesign?
2. CI pipeline succeeded but runtime failed in PROD due to env config. What controls missing?

## Trainer Notes
- Analogy: Caching is keeping a ready reference notebook instead of calling HQ each time.
- Emphasize operational maturity, not only coding.

## Assignment
Implement one cached reference service, one SLA rule, and one Maven build/deploy pipeline with environment property overrides.

---

## Cross-Module Production Engineering Playbook

### 1) Performance and Tuning Concepts
- Thread/work manager sizing based on expected TPS.
- Connection pool tuning for backend services.
- Timeout budget design:
  - Consumer timeout > OSB timeout > backend timeout.
- Payload optimization:
  - Remove unnecessary nodes early.
  - Prefer streaming-friendly transformations.
- Caching strategy for static/slow-changing data.
- Load test checkpoints:
  - P95 latency
  - Error percent
  - Queue depth
  - CPU and heap usage

### 2) Monitoring and Support Workflow (L1/L2/L3)
L1 (NOC):
- Availability, JVM health, alert acknowledgement.

L2 (Middleware Support):
- Check logs, stuck threads, queue depth, endpoint status.
- Retry/reprocess safe failed transactions when SOP allows.

L3 (Integration Dev):
- Root cause analysis, code/config fixes, performance improvements.
- Permanent corrective action and knowledge-base updates.

Incident flow:
1. Alert -> Ticket
2. Impact assessment
3. Workaround or failover
4. Permanent fix and RCA
5. Post-incident review

### 3) Production Deployment Lifecycle
1. Developer unit tests in local/DEV.
2. Peer review and merge.
3. CI package with Maven.
4. Deploy to TEST -> Integration test.
5. Deploy to UAT -> business signoff.
6. CAB approval for PROD.
7. Blue/green or rolling deployment.
8. Post-deploy smoke test and monitoring.

### 4) Versioning Strategy
- Contract version in namespace and endpoint path (`v1`, `v2`).
- Backward-compatible changes in minor versions.
- Breaking changes require parallel version support window.
- Deprecation policy with announced retirement timeline.

### 5) Logging Strategy
Mandatory log fields:
- Correlation ID
- Service name and operation
- Consumer ID/channel
- Start/end timestamps and elapsed time
- Error code category

Rules:
- Never log full PII or credentials.
- Use masked logging for sensitive fields.
- Separate business audit logs and technical logs.

### 6) Error Handling Framework Design
Standard framework components:
1. Global error XSD and catalog.
2. Reusable fault mapping pipeline template.
3. Error code taxonomy (`VAL`, `BUS`, `INT`, `SYS`, `SEC`).
4. Alert severity mapping (P1/P2/P3).
5. Reprocessing and compensation guidelines.

Deliverable from students:
- Error catalog document + implemented reusable fault sub-flow.

---

# FINAL CAPSTONE PROJECT: Telecom Omni-Channel Order and Recharge Integration

## Objective
Build a production-like integration solution where mobile/web channels use OSB to process:
1. New SIM order
2. Recharge transaction
3. Customer 360 dashboard

The project must include development + support readiness artifacts.

## Capstone Architecture
```text
Channels (App/Web/Partner)
      |
      v
API Gateway (edge auth/throttle)
      |
      v
OSB Layer
  - Order Proxy
  - Recharge Proxy
  - Dashboard Proxy (split-join)
  - Shared validation/error framework
      |
      +--> CRM Service
      +--> Billing Service
      +--> Inventory Service
      +--> Offer Service
      +--> Notification REST Service
      |
      v
JMS for async reliability + DLQ
      |
Monitoring (EM + logs + SLA alerts)
```

## Mandatory Capstone Features
- Contract-first WSDL/XSD design
- Canonical data model
- Content-based routing
- One dynamic route
- Service callout enrichment
- One split-join aggregation
- SOAP-to-REST mediation
- JMS reliable queue with retry + DLQ
- Security policy (auth + authorization)
- Caching for reference lookup
- SLA alert rule
- Standard error framework with correlation IDs

## Capstone Hands-on Execution Plan
1. Create project structure and naming standards.
2. Build shared schemas and common error model.
3. Implement order flow (validation + transform + route).
4. Implement recharge reliable async flow (JMS + retry + DLQ).
5. Implement dashboard split-join flow.
6. Add enrichment and dynamic routing.
7. Apply security policies and service accounts.
8. Configure cache and SLA alerts.
9. Execute functional, negative, and performance smoke tests.
10. Prepare deployment package and support runbook.

## Sample End-to-End Test Payloads
Order request:
```xml
<tel:createOrderRequest xmlns:tel="http://capstone/telco/order/v1">
  <tel:orderId>ORD9001</tel:orderId>
  <tel:customerId>C12345</tel:customerId>
  <tel:planCode>P499</tel:planCode>
</tel:createOrderRequest>
```

Order response:
```xml
<tel:createOrderResponse xmlns:tel="http://capstone/telco/order/v1">
  <tel:status>ACCEPTED</tel:status>
  <tel:crmRef>CRM77881</tel:crmRef>
  <tel:correlationId>CORR-ORD9001</tel:correlationId>
</tel:createOrderResponse>
```

Recharge event:
```xml
<tel:rechargeEvent xmlns:tel="http://capstone/telco/recharge/v1">
  <tel:eventId>EVT5001</tel:eventId>
  <tel:msisdn>919810001111</tel:msisdn>
  <tel:amount>199</tel:amount>
</tel:rechargeEvent>
```

Dashboard response:
```xml
<tel:dashboardResponse xmlns:tel="http://capstone/telco/dashboard/v1">
  <tel:balance>425.00</tel:balance>
  <tel:activeOffers>2</tel:activeOffers>
  <tel:openTickets>1</tel:openTickets>
</tel:dashboardResponse>
```

## Production Support Simulation (Mandatory)
Students rotate through roles:
- Shift A: L2 support engineer
- Shift B: L3 integration engineer
- Shift C: Release engineer

Simulated incidents:
1. Backend timeout surge
2. Queue depth breach
3. Certificate expiry alert
4. Bad deployment rollback

Expected handling:
- Incident triage
- Communication update draft
- Temporary workaround
- RCA with preventive action

## Capstone Deliverables
1. OSB code and deployable artifacts
2. API/service contract document
3. Error catalog and logging matrix
4. SLA/monitoring dashboard screenshot set
5. Deployment runbook
6. Support SOP (L2/L3)
7. RCA template filled for one simulated incident

## Capstone Evaluation Rubric
- Functional correctness: 30%
- Production-grade error/security design: 20%
- Performance/reliability implementation: 20%
- Support readiness (logs, runbook, SOP): 20%
- Code/config quality and naming standards: 10%

---

## Trainer Delivery Notes (How to Run This as Corporate Internal Training)
- Start each module with a production incident story, then explain the concept.
- Keep lecture-to-lab ratio near 35:65.
- After every lab, run a 10-minute "support war room" simulation.
- Ask students to maintain a personal "integration troubleshooting notebook."
- Evaluate not only happy-flow coding but also failure handling discipline.

## Completion Outcome
By course end, learners should be able to:
1. Design OSB integrations using enterprise patterns.
2. Implement secure, reliable, and observable services.
3. Handle L2/L3 production issues with structured troubleshooting.
4. Participate confidently in real telecom/banking/ecommerce integration projects.
