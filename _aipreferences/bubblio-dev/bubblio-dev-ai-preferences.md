---
api_specs:
- filename: bubblio-dev-agent-keys-api-openapi.yml
  format: yaml
  label: bubblio-dev Agent Keys API
  slug: bubblio-dev-agent-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bubblio-dev/openapi/bubblio-dev-agent-keys-api-openapi.yml
- filename: bubblio-dev-approvals-api-openapi.yml
  format: yaml
  label: bubblio-dev Approvals API
  slug: bubblio-dev-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bubblio-dev/openapi/bubblio-dev-approvals-api-openapi.yml
- filename: bubblio-dev-discovery-api-openapi.yml
  format: yaml
  label: bubblio-dev Discovery API
  slug: bubblio-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bubblio-dev/openapi/bubblio-dev-discovery-api-openapi.yml
- filename: bubblio-dev-mcp-api-openapi.yml
  format: yaml
  label: bubblio-dev MCP API
  slug: bubblio-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bubblio-dev/openapi/bubblio-dev-mcp-api-openapi.yml
- filename: bubblio-dev-platform-push-api-openapi.yml
  format: yaml
  label: bubblio-dev Platform Push API
  slug: bubblio-dev-platform-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bubblio-dev/openapi/bubblio-dev-platform-push-api-openapi.yml
- filename: bubblio-dev-platform-sync-api-openapi.yml
  format: yaml
  label: bubblio-dev Platform Sync API
  slug: bubblio-dev-platform-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bubblio-dev/openapi/bubblio-dev-platform-sync-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Tool calls execute against endpoints you define, signed so you can verify they came from us.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: For paid actions you declare, money moves buyer → your own Stripe account — Bubblio never holds funds and takes no cut.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://bubblio.dev/llms.txt
    x-probed: https://bubblio.dev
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
name: bubblio-dev
provenance_date: '2026-11-09'
provider_name: bubblio-dev
provider_slug: bubblio-dev
slug: bubblio-dev-ai-preferences
source_date: '2026-11-09'
source_filename: bubblio-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bubblio.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: bubblio-dev\naid: bubblio-dev\nurl: https://bubblio.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Tool calls execute against endpoints you define, signed so you can verify they came from us.\nagent_purchases:\n  stance: conditional\n  text: For paid actions you declare, money moves buyer → your own Stripe account — Bubblio never holds funds and\n    takes no cut.\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bubblio.dev/llms.txt\n  x-probed: https://bubblio.dev\n"
source_yaml_url: https://artifacts.apis.io/bubblio-dev/ai-preferences/bubblio-dev-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from bubblio-dev's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Payments
- Automation
- Platform
- Agents
---
