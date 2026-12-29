# SaaS Core Agent Plugin

Official ultra-thin Antigravity & MCP plugin for building, configuring, and verifying multi-tenant applications backed by **SaaS Core** and **`@saas/ds`**.

All authoritative playbooks, `@saas/ds` Brand DNA Design Brain guides, live schemas, and staging automation tools are loaded live from your SaaS Core Control Plane `/mcp` server.

## Setup (3 Steps)

1. **Install the plugin:**

   ```bash
   agy plugin install https://github.com/shawnholman/saas-core-plugin
   ```

2. **Enable & configure credentials** in the plugin settings:

   - `SAAS_CORE_CP_URL`: `https://saas.holmantechnologies.com` (or your staging/local URL, without trailing slash)
   - `SAAS_AUTOMATION_TOKEN`: nonprod token minted using the link in the setup dialog

3. **Start building:** the plugin runs an upfront setup check and guides the rest (including SDK/registry access before scaffolding). Automation tokens target `dev`/`staging` only — `production` promotion stays human TOTP-gated in Console.

## Companion Infrastructure Kit

- **Terraform Modules & Reusable GitHub Actions:** [`shawnholman/saas-core-infra`](https://github.com/shawnholman/saas-core-infra)
- **License:** MIT ([`LICENSE`](LICENSE))
