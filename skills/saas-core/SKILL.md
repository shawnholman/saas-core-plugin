---
name: saas-core
description: "Thin MCP activation router for SaaS Core & @saas/ds. Runs upfront MCP/SDK setup preflight and loads authoritative skills, Brand DNA design guides, live site schemas, and nonprod staging automation tools from the connected saas-core Control Plane MCP server."
---

# SaaS Core & `@saas/ds` (Live MCP Router)

All authoritative playbooks, `@saas/ds` Brand DNA guides, SDK manifests, and site schemas are served live by the connected **`saas-core`** MCP server. Never guess SDK symbols, component selectors, or configuration fields from memory.

## Upfront Setup Preflight (Run First)

1. **Verify `saas-core` MCP connectivity**:
   - If `saas-core` MCP tools are unavailable or return `401`/`403`, pause and guide the user step-by-step to enable the plugin and set `SAAS_CORE_CP_URL` (default `https://saas.holmantechnologies.com`, or their staging/local URL without trailing slash) and a nonprod `SAAS_AUTOMATION_TOKEN` from Console (`https://saas.holmantechnologies.com/console/account`).
2. **Upfront local SDK & registry preflight** *(new-app, scaffolding, `saas-ds`, or setup requests only — before discovery, Stage 1 Studio, or code generation)*:
   - Load `saas_get_pillar_guide(pillar="app-scaffolding")` live from `/mcp` and verify `saas-client`, `saas-telemetry`, `saas-ds`, and `@saas/*` (or `saas-core/saas-php`) installation & registry access right away. Walk the user through any auth fixes before building. Skip local package checks only for pure Control Plane ops (e.g., staging config or readiness audits).

## Load Live Guides & Contracts from `saas-core` MCP

1. **Full SaaS Core Entry Router**: read `saas://skills/saas-core/SKILL.md` — or call `saas_get_pillar_guide(pillar="index")`.
2. **`@saas/ds` Design System skill** *(for any frontend or Brand DNA UI work)*: read `saas://skills/saas-ds/SKILL.md` — or call `saas_ds_get_guide(guide="SKILL.md")`.
3. **Targeted contracts & playbooks on demand**:
   - `saas_sdk_lookup(framework=..., pillar=..., query=...)` for Python, PHP, Angular, `@saas/ds`, `@saas/e2e-kit`, and Terraform/CI refs.
   - `saas_get_site_schema(section=...)` for live Control Plane site/env schemas and provider descriptors.
   - `saas_get_pillar_guide(pillar="<slug>")` and `saas_ds_get_guide(guide="<slug>")` for focused pillar or Design Brain playbooks.

## Guardrails

- Follow the live Entry Router loaded above (including greenfield scoping and Stage 1 Studio gates for new apps).
- Nonprod only: automation tokens manage `dev`/`staging`; `production` promotion stays human TOTP-gated in Console.
