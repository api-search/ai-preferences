---
api_specs:
- filename: audifact-io-account-api-openapi.yml
  format: yaml
  label: Audifact Account API
  slug: audifact-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-account-api-openapi.yml
- filename: audifact-io-admin-api-openapi.yml
  format: yaml
  label: Audifact Admin API
  slug: audifact-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-admin-api-openapi.yml
- filename: audifact-io-agents-api-openapi.yml
  format: yaml
  label: Audifact Agents API
  slug: audifact-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-agents-api-openapi.yml
- filename: audifact-io-auth-api-openapi.yml
  format: yaml
  label: Audifact Auth API
  slug: audifact-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-auth-api-openapi.yml
- filename: audifact-io-events-api-openapi.yml
  format: yaml
  label: Audifact Events API
  slug: audifact-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-events-api-openapi.yml
- filename: audifact-io-explorer-api-openapi.yml
  format: yaml
  label: Audifact Explorer API
  slug: audifact-io-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-explorer-api-openapi.yml
- filename: audifact-io-internal-api-openapi.yml
  format: yaml
  label: Audifact Internal API
  slug: audifact-io-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-internal-api-openapi.yml
- filename: audifact-io-ledger-api-openapi.yml
  format: yaml
  label: Audifact Ledger API
  slug: audifact-io-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-ledger-api-openapi.yml
- filename: audifact-io-mcp-api-openapi.yml
  format: yaml
  label: Audifact MCP API
  slug: audifact-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-mcp-api-openapi.yml
- filename: audifact-io-org-api-openapi.yml
  format: yaml
  label: Audifact Org API
  slug: audifact-io-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-org-api-openapi.yml
- filename: audifact-io-verification-api-openapi.yml
  format: yaml
  label: Audifact Verification API
  slug: audifact-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-verification-api-openapi.yml
- filename: audifact-io-web-api-openapi.yml
  format: yaml
  label: Audifact Web API
  slug: audifact-io-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/audifact-io/openapi/audifact-io-web-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Do not abuse the API (excessive automated scraping of the Service, credential stuffing, or attempts to disrupt integrity verification).
  agent_onboarding:
    stance: unstated
    text: null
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
    x-probed: https://audifact.io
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
name: Audifact
provenance_date: '2026-11-09'
provider_name: Audifact
provider_slug: audifact-io
slug: audifact-io-ai-preferences
source_date: '2026-11-09'
source_filename: audifact-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://audifact.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Audifact\naid: audifact-io\nurl: https://audifact.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Do not abuse the API (excessive automated scraping of the Service, credential stuffing, or attempts to disrupt\n    integrity verification).\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://audifact.io\n"
source_yaml_url: https://artifacts.apis.io/audifact-io/ai-preferences/audifact-io-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Audifact's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Auditing
- Ledger
- Compliance
- Agents
- Platform
---
