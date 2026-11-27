---
api_specs:
- filename: cerbos-admin-audit-api-openapi.yml
  format: yaml
  label: Cerbos Admin Audit API
  slug: cerbos-admin-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cerbos/openapi/cerbos-admin-audit-api-openapi.yml
- filename: cerbos-admin-policies-api-openapi.yml
  format: yaml
  label: Cerbos Admin Policies API
  slug: cerbos-admin-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cerbos/openapi/cerbos-admin-policies-api-openapi.yml
- filename: cerbos-admin-schemas-api-openapi.yml
  format: yaml
  label: Cerbos Admin Schemas API
  slug: cerbos-admin-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cerbos/openapi/cerbos-admin-schemas-api-openapi.yml
- filename: cerbos-admin-store-api-openapi.yml
  format: yaml
  label: Cerbos Admin Store API
  slug: cerbos-admin-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cerbos/openapi/cerbos-admin-store-api-openapi.yml
- filename: cerbos-check-api-openapi.yml
  format: yaml
  label: Cerbos Check API
  slug: cerbos-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cerbos/openapi/cerbos-check-api-openapi.yml
- filename: cerbos-plan-api-openapi.yml
  format: yaml
  label: Cerbos Plan API
  slug: cerbos-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cerbos/openapi/cerbos-plan-api-openapi.yml
- filename: cerbos-server-api-openapi.yml
  format: yaml
  label: Cerbos Server API
  slug: cerbos-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cerbos/openapi/cerbos-server-api-openapi.yml
- filename: cerbos-auth-zen-api-openapi.yml
  format: yaml
  label: Cerbos Auth ZEN API
  slug: cerbos-auth-zen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cerbos/openapi/cerbos-auth-zen-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Site
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Site
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.cerbos.dev/llms.txt
    x-probed: https://www.cerbos.dev
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Cerbos
provenance_date: '2026-11-09'
provider_name: Cerbos
provider_slug: cerbos
slug: cerbos-ai-preferences
source_date: '2026-11-09'
source_filename: cerbos-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cerbos.dev/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cerbos\naid: cerbos\nurl: https://www.cerbos.dev/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Site\nagent_actions:\n  stance: prohibited\n  text: to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://www.cerbos.dev/llms.txt\n  x-probed: https://www.cerbos.dev\n"
source_yaml_url: https://artifacts.apis.io/cerbos/ai-preferences/cerbos-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Cerbos's own page on 2026-11-09.
synthetic: false
tags:
- ABAC
- Access Control
- Authorization
- AuthZEN
- Open Source
- PBAC
- PDP
- Permissions
- Policy as Code
- RBAC
- ReBAC
- Zero Trust
---
