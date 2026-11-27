---
api_specs:
- filename: canishop-ai-api-openapi.json
  format: json
  label: CanIShop API API
  slug: canishop-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canishop-ai/openapi/_original/canishop-ai-api-openapi.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: conditional
    text: All agent API and MCP access requires a registered agent with a valid OAuth token or API key.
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
    llms_txt_url: https://canishop.ai/llms.txt
    x-probed: https://canishop.ai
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
name: CanIShop
provenance_date: '2026-11-09'
provider_name: CanIShop
provider_slug: canishop-ai
slug: canishop-ai-ai-preferences
source_date: '2026-11-09'
source_filename: canishop-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://canishop.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CanIShop\naid: canishop-ai\nurl: https://canishop.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: All agent API and MCP access requires a registered agent with a valid OAuth token or API key.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://canishop.ai/llms.txt\n  x-probed: https://canishop.ai\n"
source_yaml_url: https://artifacts.apis.io/canishop-ai/ai-preferences/canishop-ai-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from CanIShop's own page on 2026-11-09.
synthetic: false
tags:
- Checkout Reviews
- Agent Directory
- AI Agents
---
