---
api_specs:
- filename: thenile-auth-api-openapi.yml
  format: yaml
  label: Nile Auth API
  slug: thenile-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-auth-api-openapi.yml
- filename: thenile-authentication-api-openapi.yml
  format: yaml
  label: Nile Authentication API
  slug: thenile-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-authentication-api-openapi.yml
- filename: thenile-compute-api-openapi.yml
  format: yaml
  label: Nile Compute API
  slug: thenile-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-compute-api-openapi.yml
- filename: thenile-credentials-api-openapi.yml
  format: yaml
  label: Nile Credentials API
  slug: thenile-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-credentials-api-openapi.yml
- filename: thenile-databases-api-openapi.yml
  format: yaml
  label: Nile Databases API
  slug: thenile-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-databases-api-openapi.yml
- filename: thenile-developers-api-openapi.yml
  format: yaml
  label: Nile Developers API
  slug: thenile-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-developers-api-openapi.yml
- filename: thenile-internal-api-openapi.yml
  format: yaml
  label: Nile Internal API
  slug: thenile-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-internal-api-openapi.yml
- filename: thenile-tenants-api-openapi.yml
  format: yaml
  label: Nile Tenants API
  slug: thenile-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-tenants-api-openapi.yml
- filename: thenile-users-api-openapi.yml
  format: yaml
  label: Nile Users API
  slug: thenile-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-users-api-openapi.yml
- filename: thenile-workspaces-api-openapi.yml
  format: yaml
  label: Nile Workspaces API
  slug: thenile-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thenile/openapi/thenile-workspaces-api-openapi.yml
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
    llms_txt_url: null
    x-probed: https://www.thenile.dev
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
name: Nile
provenance_date: '2026-11-10'
provider_name: Nile
provider_slug: thenile
slug: thenile-ai-preferences
source_date: '2026-11-10'
source_filename: thenile-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.thenile.dev/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nile\naid: thenile\nurl: https://www.thenile.dev/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Site\nagent_actions:\n  stance: prohibited\n  text: to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.thenile.dev\n"
source_yaml_url: https://artifacts.apis.io/thenile/ai-preferences/thenile-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Nile's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Database
- PostgreSQL
- Serverless
- Multi-Tenant
- Authentication
- B2B SaaS
---
