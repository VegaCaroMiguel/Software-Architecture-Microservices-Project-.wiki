# Provesi · Microservices Engineering Wiki

> **Sprint 4 — Architecture & Quality Attributes**  
> Architecture documentation, controlled experiments, measured results, and engineering decisions.

| Quality attribute | Primary result | Status |
| --- | --- | --- |
| **Latency · ASR #42** | 320 ms average, 378 ms maximum, and 0.00% errors with 100 concurrent users | **PASS** |
| **Security · ASR #45** | AWS WAF blocked excessive traffic with HTTP 403 while preserving legitimate access | **PARTIALLY VERIFIED** |
| **Maintainability · ASR #27** | Measurement contract and experimental plan defined | **VALIDATION PENDING** |

## Executive summary

This Wiki documents the design and validation of three quality attributes within the Provesi microservices architecture:

1. **Latency:** a detailed product query must respond in less than one second under the expected load of 100 concurrent users.
2. **Security and availability:** a source generating excessive traffic must be temporarily blocked without affecting legitimate users from other IP addresses.
3. **Maintainability:** a new validation rule must be implemented in an independent microservice without modifying Productos or Pedidos while preserving existing behavior.

The documentation explicitly separates:

- Architecture design.
- Experiment configuration.
- Measured results.
- Technical interpretation.
- Limitations and missing evidence.

## Evaluated architecture

```mermaid
flowchart TB
    C["API Clients<br/>JMeter · Postman · Application"] --> CF["Amazon CloudFront"]
    CF --> WAF["AWS WAF<br/>Rate-based Protection"]
    WAF --> ALB["Application Load Balancer<br/>Path Routing"]
    ALB --> P["Productos Microservice<br/>Spring Boot · ECS Fargate"]
    P --> DB["Amazon RDS PostgreSQL"]
```

> [!NOTE]
> This diagram represents the request path directly evaluated by the latency and security experiments. Other microservices remain independently deployable and outside the measured critical path.

## Technology stack

| Layer | Technologies |
| --- | --- |
| **Backend** | Spring Boot, Django, and Go |
| **APIs** | REST/HTTP and JSON |
| **Containers** | Docker and Amazon ECR |
| **Runtime** | Amazon ECS Fargate |
| **Routing** | Application Load Balancer |
| **Edge security** | Amazon CloudFront and AWS WAF |
| **Persistence** | PostgreSQL and MongoDB, depending on the microservice |
| **Observability** | Amazon CloudWatch |
| **Testing** | Apache JMeter and Postman |

## Quality Attribute Scorecard

| ASR | Acceptance criterion | Primary evidence | Status |
| --- | --- | --- | --- |
| **Latency #42** | Response time < 1 s with 100 concurrent users | 320 ms average, 378 ms maximum, 0.00% errors | **PASS** |
| **Security #45 · Blocking** | Block an IP exceeding 120 requests/minute | 119 HTTP 403 responses in the documented run | **PASS** |
| **Security #45 · Availability** | Another IP retains access with latency < 1.5 s | HTTP 200 in 138 ms | **PASS FOR THE OBSERVATION** |
| **Security #45 · Mitigation** | Mitigation ≤ 30 s after crossing the threshold | Required timestamps were not supplied | **EVIDENCE PENDING** |
| **Maintainability #27** | < 4 h, duplication ≤ 1%, complexity < 10, success ≥ 99% at 150 TPS | Measurement plan defined | **VALIDATION PENDING** |

## Documentation

### Leadership and standards

- [Sprint 4 Engineering Leadership](Leader)

### Latency experiment

- [Design](Latency-Experiment-Design)
- [Implementation and Results](Latency-Experiment-Implementation)

### Security experiment

- [Design](Security-Experiment-Design)
- [Implementation and Results](Security-Experiment-Implementation)

### Maintainability

- [Maintainability ASR](Maintainability-ASR)

## Documentation principles

- **Evidence before claims:** every conclusion is connected to an observable result.
- **Reproducibility:** endpoints, workloads, thresholds, and tools are documented.
- **Traceability:** each ASR maps to acceptance criteria and evidence.
- **Portability:** diagrams use Mermaid and images use relative paths.
- **Transparency:** unavailable metrics are reported as pending rather than estimated.
- **Controlled scope:** the documentation does not make capacity claims beyond the executed tests.

---

**Project:** Provesi / Inventum  
**Sprint:** 4  
**Documentation owner:** Miguel Vega