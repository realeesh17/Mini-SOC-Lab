# Mini SOC Lab Architecture

## Purpose

Describe the intended components and trust boundaries for the Mini SOC Lab. This is a design document; it does not claim that any component has been deployed or integrated yet.

## Logical topology

```text
        Isolated lab segment
┌───────────────────────────────────────────────┐
│                                               │
│  Authorized lab endpoints                    │
│  ├─ Linux: journald / authentication logs     │
│  └─ Windows (optional): event telemetry       │
│           │ Wazuh Agent                       │
│           ▼                                   │
│  Wazuh Manager ──► Wazuh Indexer              │
│       │                    │                  │
│       └─ Wazuh Dashboard   └── read-only API ─┼────┐
└───────────────────────────────────────────────┘    │
                                                     ▼
                                           Mini SOC FastAPI
                                           ├─ event/query API
                                           ├─ detection engine
                                           └─ investigation API
                                                     │ REST
                                                     ▼
                                           Mini SOC Dashboard
```

The Wazuh stack remains responsible for agent-based collection, indexing, and its own security monitoring features. The Mini SOC application is a learning and investigation layer: it will present selected telemetry, apply project-owned explainable rules, and connect alerts to evidence.

## Component responsibilities

| Component | Responsibility | Boundary |
|---|---|---|
| Lab endpoints | Generate normal system and authentication telemetry | Must be owned/authorized and isolated |
| Wazuh Agent | Forward configured endpoint telemetry | Enroll only designated lab hosts |
| Wazuh Manager | Receive agent data and manage Wazuh rules/alerts | Admin access restricted to the operator |
| Wazuh Indexer | Store and search collected event data | Not directly exposed to untrusted clients |
| Wazuh Dashboard | Native SIEM operations and event review | Lab-only access |
| FastAPI service | Read selected telemetry, serve application APIs, evaluate project rules | No public exposure by default; validate all inputs |
| SOC Dashboard | Show event freshness, alerts, evidence, and investigation timelines | Render untrusted event strings safely |
| Reports/evidence | Capture sanitized results and known limitations | Exclude secrets and personal/sensitive data |

## Data flow

1. An authorized endpoint produces system, authentication, or supported process events.
2. Its Wazuh Agent forwards configured telemetry to the Wazuh Manager.
3. Wazuh processes events and stores searchable data in the Wazuh Indexer; Wazuh's own rules may generate Wazuh alerts.
4. The Mini SOC API reads only the data required for its user-facing features through a supported Wazuh interface.
5. The project detection engine evaluates normalized events and emits an explainable match with event references.
6. The dashboard displays alert severity, timestamps, data freshness, rationale, and supporting events.
7. An analyst reviews the evidence and records a conclusion; the application must not label a detection as confirmed compromise automatically.

## Security and privacy controls

- Keep the manager, indexer, API, and dashboard on localhost or a private isolated lab network unless a later deployment design explicitly requires otherwise.
- Use least-privilege credentials for any API integration; store secrets in ignored local configuration, never in source or fixtures.
- Prefer read-only Wazuh access for the Mini SOC API.
- Validate API inputs, limit query ranges/results, and avoid returning raw secrets or unrelated host data.
- Escape/encode event content when rendered in the browser.
- Record event provenance and timestamps; distinguish unavailable data from an empty result.
- Sanitize all evidence before committing it.

## Deployment and resource notes

The first implementation should target a single-host lab appropriate to the available hardware. Wazuh resource requirements vary by version, event volume, retention, and deployment mode. Confirm current official sizing guidance before selecting VM/container memory, disk, and CPU limits. Do not put unsupported default limits into a deployment configuration.

## Operational questions for implementation

- Which Linux distribution and optional Windows endpoint are in scope?
- Which Wazuh version and supported API will be used?
- Which fields and index/data streams are required for each planned detection?
- How will the application authenticate to Wazuh without exposing credentials to the browser?
- How will ingestion lag, parsing failures, and unavailable integrations appear in the UI?
- What retention and sanitization rules apply to sample logs and investigation evidence?
