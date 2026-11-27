---
api_specs:
- filename: aircover-discovery-api-openapi.yml
  format: yaml
  label: Aircover Discovery API
  slug: aircover-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircover/openapi/aircover-discovery-api-openapi.yml
- filename: aircover-mcp-api-openapi.yml
  format: yaml
  label: Aircover MCP API
  slug: aircover-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircover/openapi/aircover-mcp-api-openapi.yml
- filename: aircover-oauth-api-openapi.yml
  format: yaml
  label: Aircover OAuth API
  slug: aircover-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aircover/openapi/aircover-oauth-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: systematic access to the Website's systems using automated software tools, such as 'bots' and 'crawlers'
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
    llms_txt_url: https://www.aircover.ai/llms.txt
    x-probed: https://www.aircover.ai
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
name: Aircover
provenance_date: '2026-11-09'
provider_name: Aircover
provider_slug: aircover
slug: aircover-ai-preferences
source_date: '2026-11-09'
source_filename: aircover-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.aircover.ai/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aircover\naid: aircover\nurl: https://www.aircover.ai/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: systematic access to the Website's systems using automated software tools, such as 'bots' and 'crawlers'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.aircover.ai/llms.txt\n\
  \  x-probed: https://www.aircover.ai\n"
source_yaml_url: https://artifacts.apis.io/aircover/ai-preferences/aircover-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Aircover's own page on 2026-11-09.
synthetic: false
tags:
- Sales Enablement
- Conversation Intelligence
- Sales Coaching
- Revenue Intelligence
- AI Agents
- MCP
- Agent-Native
- CRM
- Meetings
- Transcription
- OAuth
- Authentication
---
