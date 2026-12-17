# Implementation Roadmap

This project is intentionally split into small, verifiable tasks. Complete each phase against the current repository state; do not treat a planned integration as implemented until it has been exercised in the lab.

## Task 1 — Create project foundation

**Scope:** Repository documentation, safe lab boundaries, architecture, and directories for planned components.

**Acceptance checks:**

- A new contributor can understand the goal, boundaries, and phased plan from the README.
- Architecture documentation describes the endpoint-to-alert data flow and component responsibilities.
- The project tree has clear homes for configuration, rules, sources, API, UI, tests, and evidence.
- Existing unrelated repositories are not modified.

## Task 2 — Build SOC dashboard

**Scope:** Dashboard shell and initial views for summary metrics, event activity, alerts, and alert details.

**Acceptance checks:**

- Layout is usable at desktop and laptop widths.
- Loading, empty, stale-data, and API-error states are distinguishable.
- Sample data is explicitly labeled and never presented as live Wazuh telemetry.
- Event content is rendered safely as untrusted input.

## Task 3 — Implement FastAPI backend

**Scope:** Typed API contracts, health/readiness reporting, and event/alert endpoints needed by the dashboard.

**Acceptance checks:**

- Input validation, bounded queries, and explicit error responses are covered by tests.
- Service status distinguishes a healthy API from an unavailable Wazuh integration.
- No secrets are returned to clients or written to tracked files.
- API documentation matches the implemented routes and response models.

## Task 4 — Integrate Wazuh

**Scope:** A reproducible lab deployment/configuration and a narrow, read-only integration with the supported Wazuh interfaces.

**Acceptance checks:**

- Setup instructions identify tested versions and host resource assumptions.
- Only designated, authorized lab agents are enrolled.
- The API can report connection and ingestion status without suppressing integration errors.
- A sanitized test event can be traced from endpoint to SIEM and API.

## Task 5 — Implement detection engine

**Scope:** Normalize the minimum event fields and evaluate versioned, explainable detection rules.

**Acceptance checks:**

- Each rule documents prerequisites, logic, time window, severity, rationale, and false-positive notes.
- Rule tests include matching, non-matching, boundary, and missing-field cases.
- Every alert includes source event references and timestamps.
- Rule failures and unsupported event shapes are observable.

## Task 6 — Implement attack reconstruction

**Scope:** Build an investigation timeline from related, authorized lab events and detections.

**Acceptance checks:**

- Timeline ordering handles timestamps and clearly labels missing/ambiguous times.
- Each conclusion links back to supporting events and distinguishes facts from analyst interpretation.
- Test cases use synthetic or explicitly lab-generated events only.
- Generated reports are sanitized and make uncertainty and data gaps explicit.

## End-to-end verification

After the phases are integrated, run a documented benign scenario inside the isolated lab, verify event ingestion, verify the expected rule outcome, inspect the supporting evidence in the dashboard, and capture sanitized screenshots. Do not scan, authenticate against, or generate traffic to public or third-party systems.
