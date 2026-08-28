# Maintainability ASR · #27

[← Home](Home)

## Status

> [!WARNING]
> **VALIDATION PENDING.**  
> The ASR is fully specified but still requires implementation, static-analysis, regression, performance, and deployment evidence.

## ASR statement

> As a **System Developer**, given that an **independent microservice** is added to validate product locations inside the warehouse and the system is operating under normal test load, when I implement a new validation rule through the microservice’s REST API, I want the change to integrate without modifying the Pedidos or Productos microservices and without affecting existing queries.
>
> The change must be completed in less than **4 hours**, with code duplication less than or equal to **1%**, cyclomatic complexity below **10**, response time below **1 second**, and a minimum success rate of **99%** during a load test of **150 transactions per second**.

## Quality Attribute Scenario

| Element | Definition |
| --- | --- |
| **Source** | System Developer |
| **Stimulus** | Implement a new validation rule |
| **Artifact** | Independent Validation microservice |
| **Environment** | Development and integration under normal load |
| **Response** | Rule deployed without modifying Productos or Pedidos |
| **Response measure** | < 4 h, duplication ≤ 1%, complexity < 10, response < 1 s, and success ≥ 99% at 150 TPS |

## Objective

Demonstrate that a validation rule can evolve inside its owning microservice without changing:

- The Productos microservice source code.
- The Pedidos microservice source code.
- The Productos or Pedidos database schemas.
- Existing queries.
- Existing API contracts.

## Expected architecture

```mermaid
flowchart TB
    C["API Client"] --> V["Validation Microservice<br/>New Rule"]
    C --> P["Productos<br/>Unchanged"]
    C --> O["Pedidos<br/>Unchanged"]
    V --> DB["Validation-owned<br/>Persistence"]
```

The rule must remain encapsulated within the service responsible for warehouse-location validation.

## Architecture rationale · #46

The architecture uses microservices packaged as Docker containers and executed on Amazon ECS Fargate.

This strategy provides:

- Independent deployment.
- Change isolation.
- Horizontal scaling.
- Reproducible configuration.
- Versioned container images.
- Rollback capability.
- Reduced coupling between domains.

| Decision | Maintainability contribution | Required evidence |
| --- | --- | --- |
| **Docker** | Reproducible and isolated builds | Dockerfile and identified image |
| **ECS Fargate** | Independent deployment | Task revision and deployment event |
| **Service-owned persistence** | Reduces schema coupling | Data ownership diagram and migrations |
| **Stable REST contract** | Avoids consumer modifications | OpenAPI specification and contract tests |
| **CI/CD** | Automates validation and deployment | Pipeline execution |
| **Rollback** | Reduces recovery time | Verified rollback procedure |
| **Blue/green deployment** | Enables controlled traffic switching | Configuration and deployment evidence |

> [!NOTE]
> CI/CD, blue/green deployment, and rollback must be described as target capabilities until pipeline and execution evidence is available.

## Acceptance criteria

| Criterion | Measurement definition | Evidence | Status |
| --- | --- | --- | --- |
| **Change isolation** | Productos and Pedidos contain no source or schema changes | Git comparison between commits | Pending |
| **Implementation time** | First implementation commit to deployed artifact | Git and CI/CD timestamps | Pending |
| **Duration < 4 hours** | Difference between start and completion | Timestamp record | Pending |
| **Duplication ≤ 1%** | Duplication in new code | SonarQube or SonarCloud | Pending |
| **Complexity < 10** | Maximum complexity per changed method | Static-analysis report | Pending |
| **Functional regression** | Existing queries continue to work | Automated tests | Pending |
| **Latency < 1 second** | Approved response-time statistic at 150 TPS | JMeter or k6 results | Pending |
| **Success ≥ 99%** | Successful requests / total requests | Load-test report | Pending |
| **Independent deployment** | Validation deployed without redeploying Productos or Pedidos | ECS and pipeline evidence | Pending |

## Response-time definition

The phrase “response time below one second” must identify the statistic being evaluated.

| Alternative | Interpretation | Evaluation |
| --- | --- | --- |
| Maximum < 1 second | Every observed request must satisfy the threshold | Strict and sensitive to isolated noise |
| **p95 < 1 second** | At least 95% of requests satisfy the threshold | **Recommended** |
| Average < 1 second | The mean satisfies the threshold | Insufficient by itself |

The selected statistic must be approved before the experiment.

Regardless of the selected criterion, the following metrics must be published:

- Average.
- p50.
- p95.
- p99.
- Maximum.
- Throughput.
- Errors.
- Timeouts.

## Experimental plan

### Phase 1 · Baseline

1. Record the initial commits for Validation, Productos, and Pedidos.
2. Execute the existing test suites.
3. Record baseline code-quality metrics.
4. Validate existing queries.
5. Preserve the pipeline result.

### Phase 2 · Implementation

1. Start the timer with the first implementation commit.
2. Implement the rule only inside Validation.
3. Add test cases for:
   - Valid location.
   - Invalid location.
   - Boundary values.
   - Missing location.
4. Update the OpenAPI contract.
5. Do not modify Productos or Pedidos.

### Phase 3 · Quality and independence

1. Compare the initial and final commits.
2. Confirm that Productos was not modified.
3. Confirm that Pedidos was not modified.
4. Execute duplication analysis.
5. Execute complexity analysis.
6. Run unit tests.
7. Run integration tests.
8. Run contract tests.
9. Run regression tests.

### Phase 4 · Load test

| Parameter | Value |
| --- | --- |
| Target throughput | 150 transactions per second |
| Warm-up | Must be documented |
| Recommended steady-state duration | 10 minutes |
| Expected requests | 90,000 |
| Required success rate | ≥ 99% |
| Latency | Approved statistic < 1 second |
| Metrics | Average, p50, p95, p99, maximum, and errors |

The following infrastructure metrics must be monitored during the test:

- ECS CPU and memory.
- Number of running tasks.
- ALB latency.
- HTTP errors.
- Database connections.
- Container restarts.
- Health-check results.

### Phase 5 · Decision

The ASR is reported as **PASS** only if every acceptance criterion is satisfied.

If any required metric or evidence is missing, the result must be **INCONCLUSIVE**, not PASS.

## Required evidence

| Evidence | Link | Result |
| --- | --- | --- |
| Pull request and changed files | _Add link_ | Pending |
| Commit comparison | _Add link_ | Pending |
| CI/CD pipeline | _Add link_ | Pending |
| Duplication report | _Add link_ | Pending |
| Complexity report | _Add link_ | Pending |
| Unit tests | _Add link_ | Pending |
| Integration tests | _Add link_ | Pending |
| Contract tests | _Add link_ | Pending |
| Regression tests | _Add link_ | Pending |
| Load-test results | _Add link_ | Pending |
| CloudWatch dashboard | _Add link_ | Pending |
| Deployment evidence | _Add link_ | Pending |

## Compliance checklist

- [ ] The change was completed in less than four hours.
- [ ] Productos was not modified.
- [ ] Pedidos was not modified.
- [ ] No external service schemas were modified.
- [ ] Code duplication is ≤ 1%.
- [ ] Cyclomatic complexity is < 10.
- [ ] Existing tests continue to pass.
- [ ] Existing queries continue to work.
- [ ] Latency satisfies the approved threshold at 150 TPS.
- [ ] Success rate is ≥ 99%.
- [ ] The service was deployed independently.
- [ ] All evidence is associated with the evaluated commit.

## Conclusion

The architecture supports maintainability through separation of responsibilities, independent deployment, and stable REST contracts.

However, architectural descriptions do not replace measurements. The ASR must remain in **VALIDATION PENDING** status until implementation time, static analysis, regression, load testing, and deployment evidence have been published.