# Latency Experiment · Design

[← Home](Home) · [Implementation and Results →](Latency-Experiment-Implementation)

## Experiment specification

| Field | Definition |
| --- | --- |
| **Title** | Product-detail query latency under concurrent load |
| **Related ASR** | ASR #42 |
| **Evaluated endpoint** | `GET /api/productos/1` |
| **Expected load** | 100 concurrent users |
| **Required threshold** | Response time below 1 second |
| **Testing tool** | Apache JMeter |
| **Additional scenarios** | 10, 200, 300, 400, and 500 concurrent users |

## ASR #42

> As a **Warehouse Operator**, given that the system normally operates with a load of **100 concurrent users**, when I request the detailed information of a product required to prepare an order, I want the system to validate the product information. This must occur with a response time below **1 second**.

## Purpose

Validate that the product-detail query and validation remain below one second under a load of 100 concurrent users.

If the criterion is not satisfied, the experiment must help identify potential bottlenecks in:

- The Productos microservice.
- The database.
- The load balancer.
- Container resource allocation.
- The database connection pool.
- The deployment infrastructure.

## Expected results

The endpoint is expected to satisfy:

| Metric | Target |
| --- | ---: |
| Average latency | < 500 ms |
| p95 latency | < 1 second |
| HTTP 5xx or timeout rate | < 1% |
| Stability | No crashes or restarts |
| Functional response | Valid JSON containing product information |

> [!IMPORTANT]
> The ASR requires a response below one second with 100 concurrent users. An average below 500 ms and p95 below one second are additional engineering targets.

## Quality Attribute Scenario

| Element | Definition |
| --- | --- |
| **Source** | Warehouse Operator or simulated API client |
| **Stimulus** | Request detailed product information |
| **Artifact** | Productos microservice and its persistence layer |
| **Environment** | Normal operation with 100 concurrent users |
| **Response** | Validate and return product information |
| **Response measure** | Response time < 1 second and error rate < 1% |

## Required infrastructure

- Productos microservice developed with Spring Boot.
- Docker image stored in Amazon ECR.
- Container running on Amazon ECS Fargate.
- Application Load Balancer for routing.
- Amazon RDS PostgreSQL as the service database.
- Apache JMeter as the load generator.
- Amazon CloudWatch for metrics and logs.
- ALB, ECS, and RDS metrics for diagnosis.

## Request path

```mermaid
sequenceDiagram
    participant J as JMeter
    participant A as Application Load Balancer
    participant P as Productos · Spring Boot
    participant R as Amazon RDS PostgreSQL

    J->>A: GET /api/productos/1
    A->>P: Route /api/productos/*
    P->>R: Query product details
    R-->>P: Product record
    P-->>J: HTTP 200 + JSON
```

## Architecture elements

### Component diagram

![Functional view of the latency experiment](assets/latency-component-diagram.png)

### Deployment diagram

![Deployment view of the latency experiment](assets/latency-deployment-diagram.png)

## Architecture styles

| Style | Application | ASR benefit | Disadvantage |
| --- | --- | --- | --- |
| **Microservices** | Productos owns product-query and validation responsibilities | Independent testing, scaling, and deployment | Increased operational complexity |
| **Layered architecture** | Controller → service → repository → database | Separation of concerns and testability | Unnecessary layers can add latency |
| **Client-server** | JMeter and consumers invoke an HTTP API | Simple and measurable request path | Network latency is included |
| **Containerized deployment** | Productos runs as a Docker container on ECS | Reproducibility and isolation | Requires correct resources and health checks |

## Tactics and patterns

| Tactic or pattern | Description | Benefit | Risk |
| --- | --- | --- | --- |
| **Decomposition by business capability** | Productos manages product-related operations | Reduces service responsibilities | Cross-domain workflows require contracts |
| **REST / Remote Procedure Invocation** | Product queries use synchronous HTTP | Easy to consume and measure | Network time affects total latency |
| **Path-based routing** | ALB routes `/api/productos/*` to Productos | Provides a unified entry point | Incorrect rules can affect availability |
| **Database per service** | Productos owns its PostgreSQL persistence | Reduces runtime coupling | Cross-service consistency is more complex |
| **Multiple service instances** | ECS can execute several Productos tasks | Enables horizontal scaling | Increases cost and database connections |
| **Health checks** | ALB sends traffic only to healthy tasks | Improves availability | Incorrect checks can remove healthy tasks |
| **Observability** | CloudWatch centralizes logs and metrics | Helps identify bottlenecks | Requires timestamp correlation |

## Technologies and rationale

| Technology | Use | Rationale | Alternatives |
| --- | --- | --- | --- |
| **Spring Boot** | Productos microservice | Mature ecosystem for REST, validation, and persistence | Quarkus, Micronaut, FastAPI |
| **Spring Data JPA** | PostgreSQL access | Integrated repositories and transactions | jOOQ, MyBatis, JDBC |
| **Docker** | Application packaging | Reproducible environment | Virtual machines |
| **Amazon ECR** | Container registry | Stores the deployed image version | GHCR, Docker Hub |
| **Amazon ECS Fargate** | Container execution | Isolation and scaling without server management | EKS, EC2 |
| **Application Load Balancer** | HTTP routing | Path routing and task distribution | API Gateway, NGINX |
| **Amazon RDS PostgreSQL** | Persistence | Managed relational database | Aurora PostgreSQL, PostgreSQL on EC2 |
| **Amazon CloudWatch** | Observability | Infrastructure logs and metrics | Datadog, Prometheus/Grafana |
| **Apache JMeter** | Load testing | HTTP concurrency and performance measurement | k6, Gatling, Locust |

Other microservices implemented with Django and Go remain decoupled and outside the critical path measured by this experiment.

## Experimental configuration

Independent scenarios will be executed with:

- 10 users.
- 100 users.
- 200 users.
- 300 users.
- 400 users.
- 500 users.

For every scenario, the following metrics must be recorded:

- Number of samples.
- Average latency.
- Minimum latency.
- Maximum latency.
- Standard deviation.
- Error rate.
- Throughput.
- Functional response.

## Procedure

1. Verify that `GET /api/productos/1` returns HTTP 200.
2. Confirm that the response contains valid product information.
3. Execute one scenario per concurrency level.
4. Preserve the JMeter Summary Report.
5. Export raw results whenever possible.
6. Compare the 100-user scenario against the ASR.
7. Use higher loads to observe degradation.
8. Correlate the results with ECS, ALB, and RDS metrics.

## Generative AI usage plan

Generative AI may be used to:

- Suggest testing scenarios.
- Support troubleshooting.
- Review documentation clarity.
- Suggest possible saturation hypotheses.

Configurations, measurements, architecture decisions, and conclusions must be validated by the engineering team against the source code, infrastructure, and collected evidence.

## Anticipated limitations

A complete performance characterization requires:

- p95 and p99 percentiles.
- Sustained duration for each scenario.
- A documented ramp-up.
- Synchronized ECS metrics.
- ALB metrics.
- RDS metrics.
- Connection-pool metrics.