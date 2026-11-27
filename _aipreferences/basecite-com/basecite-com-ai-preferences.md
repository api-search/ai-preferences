---
api_specs:
- filename: basecite-com-admin-api-openapi.yml
  format: yaml
  label: BaseCite Admin API
  slug: basecite-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecite-com/openapi/basecite-com-admin-api-openapi.yml
- filename: basecite-com-ai-api-openapi.yml
  format: yaml
  label: BaseCite AI API
  slug: basecite-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecite-com/openapi/basecite-com-ai-api-openapi.yml
- filename: basecite-com-oauth-api-openapi.yml
  format: yaml
  label: BaseCite OAuth API
  slug: basecite-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecite-com/openapi/basecite-com-oauth-api-openapi.yml
- filename: basecite-com-organizations-api-openapi.yml
  format: yaml
  label: BaseCite Organizations API
  slug: basecite-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecite-com/openapi/basecite-com-organizations-api-openapi.yml
- filename: basecite-com-portal-api-openapi.yml
  format: yaml
  label: BaseCite Portal API
  slug: basecite-com-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecite-com/openapi/basecite-com-portal-api-openapi.yml
- filename: basecite-com-sandbox-api-openapi.yml
  format: yaml
  label: BaseCite Sandbox API
  slug: basecite-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basecite-com/openapi/basecite-com-sandbox-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: bounded AI/MCP/API access
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: bounded AI/MCP/API retrieval for customer-submitted, unverified materials
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://basecite.com/llms.txt
    x-probed: https://basecite.com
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
name: BaseCite
provenance_date: '2026-11-09'
provider_name: BaseCite
provider_slug: basecite-com
slug: basecite-com-ai-preferences
source_date: '2026-11-09'
source_filename: basecite-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://basecite.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BaseCite\naid: basecite-com\nurl: https://basecite.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: bounded AI/MCP/API retrieval for customer-submitted, unverified materials\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: bounded AI/MCP/API access\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://basecite.com/llms.txt\n  x-probed:\
  \ https://basecite.com\n"
source_yaml_url: https://artifacts.apis.io/basecite-com/ai-preferences/basecite-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from BaseCite's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Evidence
- Platform
- Privacy
---
