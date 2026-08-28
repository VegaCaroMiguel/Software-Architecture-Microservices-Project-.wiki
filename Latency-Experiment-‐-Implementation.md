# Latency Experiment · Implementation and Results

[← Design](Latency-Experiment-Design) · [Home](Home)

## Executive result

> [!TIP]
> **ASR #42: PASS.**  
> With 100 concurrent users, the service recorded an average latency of **320 ms**, a maximum of **378 ms**, and an error rate of **0.00%**.

The observed maximum provided **622 ms of headroom** against the one-second threshold.

## Test objective

Measure latency, throughput, error rate, and stability for the Productos microservice deployed on AWS.

## Evaluated endpoint

```http
GET /api/productos/1
```

The endpoint retrieves the detailed information of a product required during the order-preparation process.

## Executed scenarios

Tests were executed with approximately:

- 10 concurrent users.
- 100 concurrent users.
- 200 concurrent users.
- 300 concurrent users.
- 400 concurrent users.
- 500 concurrent users.

JMeter reported an error rate of **0.00%** in every scenario.

## Measured results

| Scenario | Samples | Average | Minimum | Maximum | Standard deviation | Error | Throughput |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 10 users | 10 | 280 ms | 270 ms | 301 ms | 8.91 ms | 0.00% | 8.5 req/s |
| 100 users | 100 | 320 ms | 272 ms | 378 ms | 28.81 ms | 0.00% | 78.2 req/s |
| 200 users | 200 | 393 ms | 275 ms | 693 ms | 69.91 ms | 0.00% | 134.1 req/s |
| 300 users | 300 | 556 ms | 279 ms | 963 ms | 167.06 ms | 0.00% | 176.6 req/s |
| 400 users | 400 | 930 ms | 282 ms | 2,150 ms | 470.92 ms | 0.00% | 136.8 req/s |
| 500 users | 500 | 1,001 ms | 275 ms | 2,382 ms | 543.36 ms | 0.00% | 168.8 req/s |

## JMeter evidence

### Scenario 1 · 10 users

![JMeter with 10 concurrent users](assets/latency-jmeter-010-users.png)

### Scenario 2 · 100 users

![JMeter with 100 concurrent users](assets/latency-jmeter-100-users.png)

### Scenario 3 · 200 users

![JMeter with 200 concurrent users](assets/latency-jmeter-200-users.png)

### Scenario 4 · 300 users

![JMeter with 300 concurrent users](assets/latency-jmeter-300-users.png)

### Scenario 5 · 400 users

![JMeter with 400 concurrent users](assets/latency-jmeter-400-users.png)

### Scenario 6 · 500 users

![JMeter with 500 concurrent users](assets/latency-jmeter-500-users.png)

## Functional evidence

![JSON response from the Productos endpoint](assets/latency-response-body.png)

The response contains product information in JSON format, including fields such as:

- `id`
- `nombre`
- `descripcion`
- `precio`

This confirms that the experiment measured latency while also validating the functional response of the service.

## Analysis by scenario

### 10 users

- Average: **280 ms**.
- Maximum: **301 ms**.
- Error rate: **0.00%**.
- Interpretation: stable behavior under low load.

### 100 users · ASR workload

- Average: **320 ms**.
- Maximum: **378 ms**.
- Error rate: **0.00%**.
- Interpretation: substantial compliance margin against the one-second threshold.

### 200 users

- Average: **393 ms**.
- Maximum: **693 ms**.
- Error rate: **0.00%**.
- Interpretation: every observed request remained below one second.

### 300 users

- Average: **556 ms**.
- Maximum: **963 ms**.
- Error rate: **0.00%**.
- Interpretation: the threshold remains satisfied, but variability increases and the maximum is only 37 ms below the limit.

### 400 users

- Average: **930 ms**.
- Maximum: **2,150 ms**.
- Error rate: **0.00%**.
- Interpretation: individual requests begin exceeding the threshold.

### 500 users

- Average: **1,001 ms**.
- Maximum: **2,382 ms**.
- Error rate: **0.00%**.
- Interpretation: both the average and maximum exceed the threshold.

## Performance profile

| Transition | Observed signal | Interpretation |
| --- | --- | --- |
| 10 → 100 users | Average increases by only 40 ms | Stable behavior at the expected load |
| 100 → 300 users | Average reaches 556 ms and maximum reaches 963 ms | Variability increases |
| 300 → 400 users | Throughput decreases while maximum latency reaches 2,150 ms | Saturation or contention signal |
| 400 → 500 users | Average latency exceeds one second | The service no longer satisfies the threshold |

> [!CAUTION]
> The throughput reduction between 300 and 400 users, followed by a partial recovery at 500 users, does not identify the bottleneck by itself. Sustained experiments and synchronized infrastructure metrics are required.

## ASR traceability

| Criterion | Evidence | Status |
| --- | --- | --- |
| Expected load of 100 concurrent users | 100 samples | **PASS** |
| Response time < 1 second | Maximum of 378 ms | **PASS** |
| Error rate < 1% | 0.00% | **PASS** |
| Product information returned | Valid JSON response | **PASS** |
| Average < 500 ms | 320 ms | **PASS** |
| p95 < 1 second | Percentile not exported | **NOT DIRECTLY MEASURED** |
| No ECS restarts | Infrastructure telemetry not supplied | **NOT DIRECTLY MEASURED** |

## Conclusion

The Productos microservice **satisfies ASR #42 under the expected load of 100 concurrent users**.

During the documented run:

- Average latency was 320 ms.
- Maximum latency was 378 ms.
- Error rate was 0.00%.
- The functional response was validated.

The additional scenarios show that every observed request remained below one second through the 300-user test. At 400 users, maximum response times exceeded the threshold. At 500 users, the average also exceeded one second.

This result demonstrates compliance at the specified normal load. It does not establish a general production capacity of 300 users without sustained tests, percentile measurements, and infrastructure telemetry.

## Recommendations

| Priority | Action | Objective |
| ---: | --- | --- |
| P0 | Export raw `.jtl` results | Calculate p50, p95, and p99 |
| P0 | Execute 10–15-minute tests | Measure steady-state capacity |
| P0 | Correlate JMeter with ECS, ALB, and RDS | Locate saturation |
| P1 | Review HikariCP and PostgreSQL connections | Reduce waiting time |
| P1 | Review queries and indexes | Optimize data access |
| P1 | Evaluate multiple ECS tasks | Measure horizontal scaling |
| P2 | Execute JMeter near the AWS region | Reduce network variability |

## Additional evidence

- [Historical repository with scripts and configuration](https://dev.azure.com/ISIS2503-202520-S2-G5-Inventum/Proyecto1/_git/Proyecto1?path=/provesi-microservices)
- [Latency testing evidence video](assets/latency-testing-video-proof.mp4)
- [Three-microservice AWS deployment video](assets/aws-three-microservices-deployment.mp4)