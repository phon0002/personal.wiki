# Feature Flags

## Intent

Enable or disable application functionality at runtime without deploying new code.

Feature flags allow teams to control behavior dynamically for safer releases, experimentation, and operational control.

---

## Context

This pattern is commonly used in:

- Continuous delivery environments
- Microservices architectures
- High-availability systems
- A/B testing scenarios
- Gradual feature rollouts
- Multi-tenant platforms

Teams need the ability to release code without immediately exposing features to all users.

---

## Problem

Without feature flags:

- Every feature requires a full deployment to release
- Rollbacks require redeployments
- Risky changes impact all users at once
- No controlled experimentation
- Difficult coordination between frontend and backend releases

This increases deployment risk and reduces agility.

---

## Solution

Introduce a runtime configuration mechanism that determines whether a feature is enabled.

Feature flags can be:

- Boolean (on/off)
- Percentage-based rollout
- User-based (target specific users/roles)
- Region-based
- Tenant-based

Flags are evaluated at runtime and determine application behavior.

Core principle:

> Deploy anytime. Release when ready.

---

## High-Level Architecture

```
Application Code
      ↓
Feature Flag SDK / Service
      ↓
Flag Configuration Store
      ↓
Admin UI / Config Management
```

---

## Types of Feature Flags

### Release Flags
Used to gradually roll out new functionality.

### Experiment Flags
Used for A/B testing and experimentation.

### Ops Flags
Used to disable features during incidents (kill switches).

### Permission Flags
Used to enable features for specific roles or tenants.

---

## Trade-offs

### Benefits

- Safer deployments
- Instant rollback without redeploy
- Gradual rollouts
- Controlled experimentation
- Reduced blast radius

### Costs

- Increased code complexity
- Technical debt if flags are not cleaned up
- Harder testing matrix
- Configuration management overhead

---

## When to Use

- Rolling out risky features
- Performing A/B tests
- Deploying incomplete features safely
- Coordinating frontend and backend releases
- Multi-tenant or region-specific features

Clear signal:

> You want to separate deployment from release.

---

## When NOT to Use

- For permanent configuration differences
- To replace proper environment configuration
- For long-lived architectural branching
- When flags are never cleaned up

Avoid turning feature flags into permanent conditional logic.

---

## Implementation Notes

### Basic Boolean Flag Example (Spring Boot)

```java
@Value("${feature.new-checkout:false}")
private boolean newCheckoutEnabled;

if (newCheckoutEnabled) {
    processNewCheckout();
} else {
    processLegacyCheckout();
}
```

### Using a Feature Flag Service (Example)

- LaunchDarkly
- Unleash
- Split
- AWS AppConfig

### Best Practices

- Name flags clearly (`feature.checkout.v2`)
- Set expiration/cleanup date
- Monitor flag usage
- Remove flags after rollout
- Avoid nested flags
- Document purpose and owner

---

## Deployment Strategy with Feature Flags

1. Deploy code with flag disabled
2. Enable flag for internal users
3. Gradually increase rollout percentage
4. Monitor metrics
5. Fully enable or disable based on results
6. Remove flag after stabilization

---

## Operational Considerations

- Flags must fail safely (default off or safe state)
- Flag evaluation should be fast and cached
- Avoid external dependency blocking application startup
- Include metrics around flag usage

---

## Example Use Case

A new payment processing flow is introduced.

- Code deployed with `feature.payment.v2 = false`
- Enabled for internal staff
- Gradually rolled out to 5%, 25%, 50%, 100%
- Metrics monitored (error rate, latency)
- After stabilization, old code removed

---

## Governance Rules

- Every flag must have:
  - Owner
  - Description
  - Cleanup date
- Flags older than 90 days must be reviewed
- No permanent flags in core domain logic
- Kill switches required for critical features

---

## Testing Strategy

- Test with flag ON
- Test with flag OFF
- Validate fallback behavior
- Include integration tests for both states

---

## Related Patterns

- Canary Deployment
- Blue-Green Deployment
- Configuration as Code
- Multi-Deployment per Repo
- A/B Testing Pattern
- Kill Switch Pattern