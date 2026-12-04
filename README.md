# Guided Intake for ServiceNow

**Replace static intake forms with AI-coached interviews that gather what assessors need the first time.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-0.0.1-informational)
![ServiceNow scoped app](https://img.shields.io/badge/ServiceNow-scoped%20app-62d84e)

[Website](https://jkegley.github.io/ServiceNow-Guided-Intake/) · [Administration guide](docs/manual.md) · [API reference](docs/manual.md#api-reference-for-agent-builders) · [Changelog](CHANGELOG.md)

---

A static form asks everyone the same questions. Assessors still bounce requests back because the answers that matter are vague, missing or buried in a free-text box.

Guided Intake turns intake into a conversation. An AI assistant (Claude, Microsoft Copilot or a portal widget) interviews the requester, explains *why* each answer matters, probes vague answers and records "I don't know" honestly. The platform scores readiness, enforces access and retention, and creates the target record only when the requester submits.

It works for any process where someone asks for something that has to be assessed: security exceptions, SPM demands, complex catalog requests and architecture reviews.

## Why it's different

- **Criteria, not questions.** Each criterion describes what assessors need to know and why. The AI phrases the question to fit the conversation, and one shared library serves every process.
- **Explainable readiness.** The score is plain arithmetic on answer status and weight, not an AI judgment, so every point can be explained.
- **Requester's words stay separate.** Each answer keeps the requester's exact words next to the AI summary, so assessors always see what was actually said.
- **Privacy by policy.** Each intake type chooses to keep responses only, a summary or the full transcript. The API refuses to store anything the policy excludes.
- **Front-end agnostic.** All logic sits behind one Scripted REST API, so you can switch between Claude, Copilot and the portal without rework.
- **No code per process.** A new intake type is a profile plus a few criteria. Add an optional subflow when submit needs routing or approvals.

## How it works

```mermaid
flowchart LR
    A["Claude · Copilot · Portal"] -->|calls as the requester| API["Guided Intake API"]
    API --> CFG["Profiles + criteria library"]
    API --> RUN["Session + responses<br/>(staging)"]
    RUN -->|on submit| T["Target record<br/>demand, exception, any table"]
```

1. **Configure.** Admins create an **intake profile** for each request type. Stewards attach criteria from the shared library, each with a requirement level and weight.
2. **Interview.** The requester describes the need in their own words. The assistant picks the profile, asks one question at a time and tracks readiness as it goes.
3. **Submit.** When must-haves are covered, the API creates the target record, either directly or through your subflow. Assessors can raise follow-ups that go straight back to the requester.

## Install

Requirements: a ServiceNow instance where you can import scoped apps from source control. Try it on a [personal developer instance](https://developer.servicenow.com/) first.

1. Fork this repository, or use it as is if you only need read access.
2. On the instance, create a **Credential** (Basic Auth with a GitHub personal access token) if the repository is private or you plan to commit back.
3. Open **Studio** and choose **Import From Source Control**.
4. Enter the repository URL, `https://github.com/<you>/ServiceNow-Guided-Intake.git`, branch `main`, and select your credential.
5. When the import finishes, the **Guided Intake** app (`x_312586_gintake`) appears in Studio.
6. Grant `x_312586_gintake.admin` to your platform team, then follow [Configuring an intake profile](docs/manual.md#configuring-an-intake-profile).

To connect an assistant, point it at `/api/x_312586_gintake/v1/intake` with per-user OAuth and follow [Guidance for agent instructions](docs/manual.md#guidance-for-agent-instructions).

## Documentation

The [administration guide](docs/manual.md) covers:

- [Roles and access](docs/manual.md#roles-and-access)
- [Configuring an intake profile](docs/manual.md#configuring-an-intake-profile)
- [Managing the criteria library](docs/manual.md#managing-the-criteria-library)
- [Building a submit subflow](docs/manual.md#building-a-submit-subflow)
- [Readiness scoring](docs/manual.md#readiness-scoring)
- [API reference for agent builders](docs/manual.md#api-reference-for-agent-builders)
- [Troubleshooting](docs/manual.md#troubleshooting)

## Roadmap

Guided Intake is at version 0.0.1. Planned work includes transcript purge scheduling, follow-up notifications, a reviewer UI action and ATF tests. See [Known gaps and roadmap](docs/manual.md#known-gaps-and-roadmap).

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). To report a security issue, see [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE) © 2026 Jake Kegley
