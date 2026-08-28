# Security Experiment · Design

[← Home](Home) · [Implementation and Results →](Security-Experiment-Implementation)

## Experiment specification

| Field | Definition |
| --- | --- |
| **Title** | Protection of the Productos microservice against excessive traffic using AWS WAF and CloudFront |
| **Related ASR** | ASR #45 |
| **Protected endpoints** | `GET /api/productos` and `GET /api/productos/*` |
| **Threshold** | More than 120 requests in one minute from one unauthenticated IP |
| **Required mitigation** | Maximum 30 seconds after crossing the threshold |
| **Legitimate availability** | Latency < 1.5 seconds and error rate < 1% |
| **Tools** | AWS WAF, CloudFront, JMeter, Postman, and CloudWatch |

## ASR #45

> As the **System**, given that an attacker is generating multiple malicious requests against the Productos endpoint, when an anomalous pattern of more than **120 requests in one minute** is detected from one unauthenticated IP address, I want the system to apply **rate limiting** and temporarily block the source to protect service availability.
>
> Mitigation must occur within **30 seconds** after the threshold is crossed. Legitimate requests from other IP addresses must retain latency below **1.5 seconds** and an error rate below **1%**.

## Purpose

Validate that:

1. Public traffic enters through Amazon CloudFront.
2. AWS WAF evaluates requests before they reach the backend.
3. An IP exceeding the configured threshold is temporarily blocked.
4. Blocked requests receive HTTP 403.
5. A legitimate client using another network path retains access.
6. The original source automatically recovers after the blocking period.

## Quality Attribute Scenario

| Element | Definition |
| --- | --- |
| **Source** | Unauthenticated client generating excessive traffic |
| **Stimulus** | More than 120 requests per minute |
| **Artifact** | CloudFront, AWS WAF, and the Productos microservice |
| **Environment** | Publicly accessible deployed service |
| **Response** | Temporary and selective blocking of the source IP |
| **Response measure** | HTTP 403, mitigation ≤ 30 s, and legitimate traffic < 1.5 s |

## Threat model

| Element | Definition |
| --- | --- |
| **Actor** | Unauthenticated client |
| **Attack surface** | Public Productos endpoints |
| **Threat** | Resource exhaustion through excessive HTTP traffic |
| **Protected assets** | ECS capacity, ALB targets, database connections, and availability |
| **Primary control** | AWS WAF rate-based rule |
| **Residual risk** | Distributed attacks, shared NAT, or direct origin access |

> [!IMPORTANT]
> This experiment validates Layer-7 rate limiting for one source IP. It does not independently demonstrate comprehensive protection against distributed or multi-vector DDoS attacks.

## Protection architecture

```mermaid
flowchart LR
    A["Excessive Client<br/>IP A"] --> CF["Amazon CloudFront"]
    L["Legitimate Client<br/>IP B"] --> CF
    CF --> W["AWS WAF<br/>Rate-based Rule"]
    W -->|"Over limit"| B["HTTP 403<br/>Blocked"]
    W -->|"Allowed"| ALB["Application Load Balancer"]
    ALB --> P["Productos<br/>ECS Fargate"]
    P --> DB["Amazon RDS PostgreSQL"]
```

## Architecture diagrams

### Component diagram

![Functional view of the security experiment](assets/security-component-diagram.png)

### Deployment diagram

![Deployment view of the security experiment](assets/security-deployment-diagram.png)

## Web ACL configuration

| Element | Value |
| --- | --- |
| Web ACL | `provesi-productos-cloudfront-waf` |
| Rule | `RateLimitProductos120PerMinute` |
| Paths | `/api/productos` and `/api/productos/*` |
| Aggregation key | IP address |
| Threshold | 120 requests/minute |
| Action | Temporary blocking |
| Observed response | HTTP 403 |

## JMeter configuration

| Parameter | Value |
| --- | ---: |
| Threads | 10 |
| Ramp-up | 1 second |
| Loop Count | 30 |
| Delay between requests | 2.5 seconds |
| Total requests | 300 |
| Approximate request rate | 240 requests/minute |

## Security tactics and patterns

| Tactic | Implementation | Benefit | Risk |
| --- | --- | --- | --- |
| **Rate limiting** | AWS WAF rate-based rule | Reduces excessive traffic | Threshold may produce false positives |
| **Early rejection** | Blocking before ALB and ECS | Preserves backend resources | All traffic must pass through CloudFront |
| **Selective blocking** | Aggregation by IP address | Other IPs retain access | Users behind the same NAT share an IP |
| **Origin protection** | Public entry through CloudFront | Makes WAF bypass more difficult | ALB must not remain publicly exposed |
| **Automatic recovery** | Temporary blocking | Prevents permanent lockout | Recovery time must be measured |
| **Observability** | WAF and CloudWatch metrics | Supports auditing | Dashboard windows must match the experiment |

## Experimental flow

```mermaid
sequenceDiagram
    participant J as JMeter · IP A
    participant W as CloudFront + WAF
    participant P as Productos
    participant L as Postman Cloud Agent · IP B

    J->>W: Excessive traffic
    W->>P: Initially allowed requests
    W-->>J: HTTP 403 after enforcement
    L->>W: Legitimate request
    W->>P: Allow IP B
    P-->>L: HTTP 200
```

## Technologies and rationale

| Technology | Use | Rationale | Alternatives |
| --- | --- | --- | --- |
| **Amazon CloudFront** | Public entry point | Enables WAF integration before the origin | API Gateway, Cloudflare |
| **AWS WAF** | Inspection and rate limiting | Managed Layer-7 protection | Cloudflare WAF, Google Cloud Armor |
| **Application Load Balancer** | Backend routing | Native ECS integration | NGINX, API Gateway |
| **Amazon ECS Fargate** | Productos runtime | Managed and isolated container execution | EKS, EC2 |
| **Amazon RDS PostgreSQL** | Persistence | Managed relational database | Aurora PostgreSQL |
| **Amazon CloudWatch** | Logs and metrics | Centralized AWS observability | Datadog, Prometheus |
| **Apache JMeter** | Controlled excessive traffic | Configurable concurrency and pacing | k6, Gatling |
| **Postman Cloud Agent** | Separate legitimate client | Supports selective-blocking validation | Remote EC2 instance, second network provider |

## Required measurements

1. Timestamp when the threshold is crossed.
2. Timestamp of the first HTTP 403 response.
3. HTTP status distribution for the excessive client.
4. Latency and error rate for the legitimate client.
5. WAF metrics during the exact experiment window.
6. Recovery time for the original client.

## Generative AI usage plan

Generative AI may support:

- Threat-model development.
- Experiment design.
- Troubleshooting.
- Documentation review.

AWS configuration, IP separation, measurements, and security conclusions must be manually validated by the engineering team.