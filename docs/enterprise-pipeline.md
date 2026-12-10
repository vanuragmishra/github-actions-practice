# Enterprise CI/CD Blueprint

~~~mermaid
flowchart TD
  Push[Push or PR] --> Verify[Lint, tests, build]
  Verify --> Security[SAST, SCA, secret and IaC scans]
  Security --> Artifact[Immutable versioned artifact]
  Artifact --> Dev[Deploy dev]
  Dev --> Smoke[Smoke and integration tests]
  Smoke --> Stage[Staging and approval]
  Stage --> Prod[Protected production]
  Prod --> Observe[Health checks and telemetry]
  Observe --> Rollback[Rollback or progressive delivery]
~~~

## Guardrails
- Minimal workflow permissions, scoped at job level.
- Pin third-party actions to reviewed full commit SHAs for hardened production workflows.
- OIDC federation; no long-lived cloud keys.
- Separate build and deploy identities; protect branches/environments.
- Build once and promote the same immutable artifact.
- Add concurrency controls, timeouts, artifact retention and explicit approvals.
- Track scan exceptions with owner and expiry; never silently suppress permanently.
- Never print secrets or place credentials in logs/artifacts.

Practice repo examples should be reviewed and adapted before production adoption.
