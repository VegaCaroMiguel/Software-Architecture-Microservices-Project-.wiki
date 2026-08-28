# Security Experiment · Implementation and Results

[← Design](Security-Experiment-Design) · [Home](Home)

## Executive result

> [!TIP]
> The experiment demonstrated **selective blocking**: the source generating excessive traffic received HTTP 403 responses, while a client using another network path received HTTP 200 in **138 ms**.

Automatic recovery of the original client was also verified through an HTTP 200 response in **511 ms**.

> [!WARNING]
> The supplied evidence does not include sufficient timestamps to calculate the exact interval between crossing the threshold and receiving the first HTTP 403. The ≤30-second mitigation requirement therefore remains pending.

## Protected endpoint

```http
GET https://dp3qzzkqki93v.cloudfront.net/api/productos
```

## Implemented architecture

```text
Client
  → Amazon CloudFront
  → AWS WAF
  → Application Load Balancer
  → Productos on ECS Fargate
  → Amazon RDS PostgreSQL
```

The Web ACL `provesi-productos-cloudfront-waf` contains the `RateLimitProductos120PerMinute` rule, applied to:

```text
/api/productos
/api/productos/*
```

## Configuration evidence

![AWS WAF Web ACL and rate-based rule](assets/security-waf-web-acl-protection-pack.png)

## Controlled JMeter test

| Configuration | Value |
| --- | ---: |
| Threads | 10 |
| Ramp-up | 1 second |
| Loop Count | 30 |
| Delay | 2.5 seconds |
| Total requests | 300 |
| Approximate request rate | 240 requests/minute |

## JMeter results

| Metric | Result |
| --- | ---: |
| Total requests | 300 |
| HTTP 200 | 181 |
| HTTP 403 | 119 |
| Blocked percentage | 39.67% |
| First denied request | Request 191 |

### First denied request

![First request denied by AWS WAF](assets/security-jmeter-first-denied-request.png)

### HTTP 403 response

![HTTP 403 response received in JMeter](assets/security-jmeter-403-response.png)

## JMeter interpretation

The execution demonstrates that:

- The endpoint was available when the experiment began.
- Part of the traffic was allowed before enforcement.
- AWS WAF began rejecting requests from the excessive source.
- Rejection was observed through HTTP 403 responses.

The number of the first denied request does not independently demonstrate the mitigation time. Timestamp evidence is required to validate the 30-second requirement.

## AWS WAF evidence

During the selected observation window, AWS recorded:

| Metric | Result |
| --- | ---: |
| Total requests | 913 |
| Allowed | 557 |
| Blocked | 356 |

These values include several executions performed during the selected period. The 181/119 results belong specifically to the documented 300-request JMeter run.

### Reconciliation

- JMeter: `181 + 119 = 300`.
- AWS WAF window: `557 + 356 = 913`.

Both sources are internally consistent, but they must not be compared one-to-one unless the same time window is used.

### AWS WAF summary

![AWS WAF summary of allowed and blocked requests](assets/security-waf-summary-report.png)

### Actions over time

![Allowed and blocked requests over time](assets/security-waf-time-range-actions.png)

### Complete Web ACL flow

![Complete Web ACL request flow](assets/security-waf-acl-big-picture.png)

### Total-traffic distribution

![Distribution of all evaluated traffic](assets/security-waf-all-traffic-distribution.png)

### Rate-limit rule distribution

![Distribution for the rate-based rule](assets/security-waf-rate-limit-distribution.png)

### Blocked-request distribution

![Distribution of blocked requests](assets/security-waf-blocked-distribution.png)

### Allowed-request distribution

![Distribution of allowed requests](assets/security-waf-allowed-distribution.png)

### Observed origin

![Traffic origin displayed as Colombia](assets/security-waf-origin-colombia.png)

Geolocation is contextual telemetry and does not guarantee the identity of the source.

### Security dashboard

![AWS security dashboard showing request spikes](assets/security-ddos-dashboard.png)

The direct evidence for rate limiting consists of the HTTP 403 responses and rate-based rule metrics. The general dashboard only provides context regarding traffic spikes.

## Legitimate-user availability

### Baseline before the test

Postman Cloud Agent confirmed that the endpoint was available:

| Status | Latency |
| --- | ---: |
| HTTP 200 | 160 ms |

![Postman Cloud Agent baseline](assets/security-postman-baseline.png)

### Access during blocking

While JMeter was receiving HTTP 403 responses, a request was executed from Postman Cloud Agent through another network path:

| Status | Latency |
| --- | ---: |
| HTTP 200 | 138 ms |

![Legitimate user accessing the service during blocking](assets/security-postman-legitimate-during-attack.png)

This demonstrates that the WAF action did not globally disable access to the service.

> [!CAUTION]
> One successful request demonstrates availability for that observation. A sustained legitimate-client stream is required to validate an error rate below 1%.

## Automatic recovery

After the load ended and the temporary protection period elapsed, the original client executed another request:

| Status | Latency |
| --- | ---: |
| HTTP 200 | 511 ms |

![Access restored after temporary blocking](assets/security-endpoint-recovered.png)

This confirms that access was automatically restored.

## ASR traceability

| Validation | Evidence | Status |
| --- | --- | --- |
| Exceed 120 requests/minute | Approximately 240 requests/minute | **PASS** |
| Receive HTTP 403 | 119 blocked requests | **PASS** |
| AWS records blocked traffic | 356 blocked requests in the selected window | **PASS** |
| Another IP retains HTTP 200 access | Successful Postman request | **PASS** |
| Legitimate latency < 1.5 seconds | 138 ms | **PASS FOR THE OBSERVATION** |
| Legitimate error rate < 1% | Only one legitimate request documented | **INSUFFICIENT EVIDENCE** |
| Mitigation ≤ 30 seconds | Timestamp delta unavailable | **EVIDENCE PENDING** |
| Original client recovers | HTTP 200 in 511 ms | **PASS** |

## Latency-overhead observation

A separate measurement without the CloudFront/WAF path reported:

| Average | Minimum | Maximum |
| ---: | ---: | ---: |
| 113 ms | 62 ms | 656 ms |

This result provides context but does not independently demonstrate that CloudFront/WAF overhead is insignificant.

A valid causal A/B comparison requires:

- The same endpoint.
- The same request count.
- The same pacing.
- The same warm-up state.
- The same region.
- The same backend resources.
- p50, p95, and p99 measurements.

## Conclusion

The experiment demonstrates that Amazon CloudFront and AWS WAF can reject excessive Layer-7 traffic from the tested source without globally blocking the service.

The following behaviors were verified:

- HTTP 403 responses for the excessive source.
- Blocked traffic recorded by AWS WAF.
- HTTP 200 access from another network path.
- Legitimate latency of 138 ms.
- Automatic recovery with HTTP 200 in 511 ms.

The ASR has **partially verified compliance**. The following evidence is required before declaring a complete PASS:

1. Timestamp when the threshold is crossed.
2. Timestamp of the first HTTP 403.
3. Calculated mitigation interval.
4. Sustained legitimate-client traffic.
5. Legitimate-client error rate.
6. Verification that the ALB cannot bypass CloudFront/WAF.

## Video evidence

- [Blocking, legitimate access, and recovery video](assets/security-waf-blocking-and-allowance.mp4)