# atto-telemetry.rs

Public Rust-first OpenTelemetry instrumentation for Atto infrastructure. Planned architecture, not implemented or verified.

## Contracts

Provide bounded traces, metrics, structured logs, W3C context propagation and optional OTLP export. Integrate with public std.telemetry contracts, actor messages, stackless continuations, durable suspension, migration, hibernation and recovery. Use span links for durable execution segments. Validate baggage; telemetry never conveys authority. Bound cardinality, queues, retries and shutdown; redact secrets and isolate tenants. Collector failure cannot compromise application correctness. Keep durable audit records separate.

## Deployment

Support local-only instrumentation and optional collectors in distributed deployments. No mandatory Kubernetes, OCI, cloud service or private dependency. Compile into the integrated self-hosted binary where appropriate.

## Implementation policy

Rust first, progressively adopt Atto. Full AOT for Atto execution, zero-GC capable deterministic reclamation, no interpreter fallback. JIT only for optimization and instrumentation. Python is blacklisted in source, scripts, tests, benchmarks, build and CI; enforce automatically. Record AI model/flavor, pin dependencies and require least privilege. Qualify cancellation, bounded memory, single/multithread parity, exporter outage, isolation and overhead before claiming support.
