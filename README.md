# Mini SOC Lab

A defensive security operations lab for learning how to collect host telemetry, centralize it with Wazuh, detect suspicious activity, and investigate alerts through a small dashboard and API.

> **Status:** Project foundation only. This repository currently contains documentation and the planned structure; the dashboard, API, Wazuh integration, and detection engine are future implementation tasks.

## Project overview

Organizations depend on servers, workstations, applications, and network devices that produce security-relevant events. When those events remain distributed, analysts can miss patterns that would be visible in a centralized monitoring system. This project will build a small, reproducible SOC-style environment that demonstrates the telemetry-to-investigation workflow.

The lab is intended for students and SOC engineering practice. It will collect logs from explicitly enrolled lab systems, normalize and analyze events, surface detections, and preserve enough evidence for an analyst to explain what happened. It is not a production SIEM or a replacement for an organization's security controls.

## Objectives

- Define a safe, isolated lab architecture and its trust boundaries.
- Collect and centralize host and authentication events.
- Integrate Wazuh as the SIEM and telemetry source.
- Provide a FastAPI service for health, event access, detections, and investigation workflows.
- Implement explainable detection rules with supporting event evidence.
- Present alert trends and investigation context in a SOC dashboard.
- Reconstruct bounded, authorized lab scenarios from the available telemetry.
- Document validation steps, limitations, and investigation findings.

## Planned capabilities

1. **Project foundation:** repository structure, architecture, safety boundaries, and task roadmap (this phase).
2. **SOC dashboard:** overview metrics, alerts, event search, and investigation detail views using clearly labeled sample data until the API is available.
3. **FastAPI backend:** typed API contracts, health/status endpoints, event and alert access, validation, and automated tests.
4. **Wazuh integration:** documented local deployment, agent enrollment for lab endpoints, and a narrow, read-only integration with Wazuh data.
5. **Detection engine:** versioned rules, event normalization, explainable matches, severity, and alert evidence.
6. **Attack reconstruction:** correlate authorized simulation events into a human-readable timeline and investigation summary.

Each phase should be independently reviewable and tested. Later phases must not silently claim an integration or detection is operational until it has been run and verified.

## Architecture

```text
┌──────────────────────────── Isolated lab network ───────────────────────────┐
│                                                                              │
│  Linux / Windows lab endpoints                                               │
│  system + authentication logs                                                │
│            │ Wazuh agent                                                    │
│            ▼                                                                 │
│  Wazuh Manager ───────► Wazuh Indexer ◄──── read-only integration ───┐       │
│       │                         │                                    │       │
│       └──── Wazuh Dashboard     └── indexed events and alerts         ▼       │
└────────────────────────────────────────────────────────────── Mini SOC API  │
                                                                    │         │
                                                       REST API ◄───┤         │
                                                                    ▼         │
                                                            SOC Dashboard     │
└─────────────────────────────────────────────────────────────────────────────┘
```

Wazuh is the central SIEM and log-management platform. The planned FastAPI service will provide a controlled application interface for the dashboard and the project's own detection/investigation workflows. It should use documented Wazuh APIs or supported data interfaces; it must not write to or mutate SIEM records as part of normal dashboard operations.

### Trust boundaries and lab rules

- Keep all targets, agents, and test traffic inside an isolated, user-controlled lab network.
- Enroll only systems that the operator owns or has explicit permission to monitor.
- Simulate scenarios only against designated lab targets. Do not scan or authenticate against public or third-party systems.
- Use synthetic events or deliberately benign, tightly bounded scenarios for demonstrations.
- Never store real passwords, access tokens, private keys, or personal data in fixtures, screenshots, or reports.
- Do not expose Wazuh, the API, or the dashboard to the public internet as part of the default setup.
- Treat detections as leads for investigation, not proof of compromise. Preserve timestamps, source, rule version, and supporting event references.

## Proposed repository structure

```text
Mini-SOC-Lab/
├── README.md
├── .gitignore
├── docs/
│   ├── architecture.md
│   └── implementation-roadmap.md
├── configurations/
│   ├── wazuh/
│   └── lab/
├── log_sources/
│   └── samples/
├── detection_rules/
├── backend/
├── frontend/
├── attack_reconstruction/
├── dashboards/
├── tests/
├── scripts/
├── evidence/
│   └── screenshots/
└── reports/
```

Folders are intentionally placeholders at this stage. Add only sanitized sample logs and screenshots; never check in live credentials or exported sensitive telemetry.

## Technology direction

| Area | Planned choice | Purpose |
|---|---|---|
| SIEM | Wazuh Manager, Indexer, Dashboard, and Agents | Collect, index, search, and review endpoint security events |
| API | Python + FastAPI | Provide typed endpoints for dashboard and investigation data |
| UI | Web dashboard (framework to be selected during the dashboard task) | Visualize alerts, event activity, and investigations |
| Detection | Project-owned, versioned rules | Explain why events match and link matches to evidence |
| Validation | Pytest for API/rule behavior; UI checks when selected | Verify contracts and expected defensive behavior |
| Lab runtime | Local virtualization or containers, subject to host capacity | Keep monitoring components and targets isolated |

The exact versions, deployment topology, and resource sizing will be recorded when implementation begins. Do not assume a specific laptop can run a full multi-VM Wazuh deployment without checking available RAM, CPU, and disk.

## Log sources and detection goals

Initial sources should be limited to events available on lab endpoints, such as Linux authentication/system logs and optional Windows event telemetry through a Wazuh agent. Network telemetry can be added later if the lab has a dedicated, authorized sensor.

Candidate detection goals:

- Repeated authentication failures from one source within a defined interval.
- A successful authentication following a burst of failures.
- Suspicious or unexpected process activity when the source provides reliable process telemetry.
- Unusual outbound connection or data-volume patterns only when suitable network telemetry exists.

Each implemented rule should specify its data prerequisites, matching logic, time window, severity, rationale, expected false positives, and the fields an analyst should inspect. A rule must report when required fields are missing rather than treating missing data as a confirmed match.

## Deliverables

- Documented lab architecture and safe operating boundaries.
- Working local monitoring components and enrolled, authorized lab log sources.
- Searchable, attributed event data and verified ingestion evidence.
- Tested detection rules with explainable evidence.
- Dashboard views and screenshots with sanitized data.
- Alert investigations and a final report describing observations, limitations, and validation evidence.

## Getting started

This phase creates the repository and documentation only. No services are started and no attack simulation is performed.

1. Review [the architecture](docs/architecture.md) and [the implementation roadmap](docs/implementation-roadmap.md).
2. Before deployment, confirm that the host has adequate resources and that the lab network is isolated.
3. Implement and validate the dashboard, API, Wazuh integration, detections, and reconstruction in separate phases.

## Project status

- [x] Establish project purpose, boundaries, and repository structure.
- [ ] Build the SOC dashboard.
- [ ] Implement the FastAPI backend.
- [ ] Integrate with Wazuh.
- [ ] Implement the detection engine.
- [ ] Implement attack reconstruction.
- [ ] Verify end-to-end ingestion, detection, and investigation with lab-only telemetry.

## Limitations

- Initial scope is educational and local; high availability, multi-tenancy, and production hardening are out of scope.
- Alert quality depends on the enabled log sources, event parsing, and host configuration.
- Missing or delayed telemetry can cause missed detections; the UI and reports should make data freshness visible.
- No benchmark or detection-coverage claim is valid until it is measured against documented test cases.

## License

License selection is intentionally deferred. Add a license before redistributing this project.
