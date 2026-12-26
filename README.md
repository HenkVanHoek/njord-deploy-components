# NjordDeploy Components Repository

[![Catalog](https://img.shields.io/badge/Catalog-143%20Services-purple.svg)](CATALOG.md)
[![Turnkey Stacks](https://img.shields.io/badge/Stacks-14%20Turnkey%20Bundles-blue.svg)](stacks/)
[![Fleet Health](https://img.shields.io/badge/Fleet%20Health-14%2F14%20Stacks%20Passed-10b981.svg)](docs/test-reports/LATEST_RUN.md)

This repository serves as the official, automated test-verified central directory for all Docker Compose templates and metadata definitions used by the [NjordDeploy](https://github.com/HenkVanHoek/njord-deploy) platform.

> 📖 **Browse the Catalog:** Explore all 140+ verified services (143 total components) with dedicated architecture guides, ports, and volume specifications in the **[Full Documentation Catalog](CATALOG.md)** or explore 14 ready-to-run **[Turnkey Stacks](stacks/)**.
>
> 🛡️ **Verified Quality & Test Reports:** View the latest Proxmox VE automated multi-environment integration test outcomes in the **[Fleet Health Dashboard](docs/test-reports/LATEST_RUN.md)**.

## Architecture & Workflow

The NjordDeploy ecosystem operates on a two-way synchronization model:

```mermaid
graph TD
    A[Remote Repository] -->|1. Fetch/Sync All| B[Local NjordDeploy Application]
    B -->|2. Edit / Add Component| C[NjordDeploy Component Editor]
    C -->|3. Validate & Upload| A
```

### 1. Developer Role (Write Access)
- The developer uses the **NjordDeploy Component Editor** to create or modify components.
- The editor has a built-in **Git Authorization Check** to verify push permissions. Only authorized developers with write permissions (either via SSH keys or Personal Access Tokens) can push updates.
- If additional contributors are added, they must be granted write access to this repository on GitHub.
- When an authorized developer triggers the upload action, the editor performs a pre-flight metadata validation check on the template header before pushing changes.

### 2. End-User Role (Read Access / Sync)
- Regular users run the NjordDeploy application locally.
- Regular users fetch and import the latest component metadata and templates from this repository directly into their local environment.
- End-users do not need write permissions; they only read the public definitions.

## Component File Standards

All template files (e.g., `docker-compose.template.yml`) must start with the following uniform metadata header:

```yaml
# status: "untested"
# last_tested_version: "none"
# platform_notes: "None"
# breaking_changes: "None"
```

- **status**: Can be `untested`, `testing`, `tested`, or `deprecated`.
- **platform_notes**: Specifically notes platform details (for example, "Targeted for ARM architecture." if the container runs on Raspberry Pi architecture).

## Component Governance & Admission Policy

To prevent a proliferation of rarely or never used components ("wildgroei"), the following governance policy is strictly enforced:
1. **Product Owner Approval:** Only components explicitly approved by the Product Owner will be admitted to the official repository.
2. **Admission Criteria:** Components must represent popular, active, and highly-requested self-hosted services that fit the Raspberry Pi/SBC ecosystem.
3. **Quality & Testing:** Any new or modified component must pass all static syntax validation and a full Proxmox integration test (marked as `status: "tested"`) before admission.
4. **Contribution Workflow:** External developers must submit updates or new components via GitHub Pull Requests (PRs). Direct pushing to the `main` branch is restricted to the Product Owner.

## Contributing

1. Clone this repository or edit via the **NjordDeploy Component Editor**.
2. Add your component and write standard docker compose templates.
3. Validate templates using the linter within the Component Editor before pushing.

### AI-Assisted Bootstrapping
To quickly add new components, you can use the **AI-Assisted Component Generator** ("Create with AI") in the Component Editor. By specifying a GitHub repository URL, the editor automatically fetches the `README.md` and any `docker-compose.yml` files from the repository, using Google Gemini to automatically generate and pre-validate the metadata, variables, and Docker Compose template.
