# ARGOS — Network Observability & Anomaly Detection

A Python-based prototype for collecting network-flow telemetry from a Kubernetes cluster and detecting unusual traffic using unsupervised learning.

## System overview

```mermaid
flowchart LR
    A[Kubernetes / Cilium Hubble] --> C[Python collectors]
    B[Netdata API] --> C
    C --> D[MongoDB]
    D --> E[Feature processing]
    E --> F[Anomaly detection]
```

- Collected network-flow events with Cilium Hubble and protocol metrics from the Netdata REST API.
- Transformed telemetry into features suitable for streaming analysis.
- Evaluated Isolation Forest, One-Class SVM, and Robust Covariance approaches.

## Repository layout

| Directory | Responsibility |
| --- | --- |
| [Logger](Logger/) | Network-flow logging and telemetry collection |
| [Model](Model/) | Anomaly detection and database-backed model experiments |

**Stack:** Python, Kubernetes, Cilium/Hubble, Netdata, MongoDB, scikit-learn.

## Scope

Historical research prototype, not a maintained production service. Running the collectors requires an equivalent telemetry environment and valid local configuration. Do not expose database credentials.
