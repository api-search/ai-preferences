---
api_specs:
- filename: onedroid-ai-api-openapi.json
  format: json
  label: Trilix MCP Assistant Api API
  slug: trilix-mcp-assistant-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onedroid-ai/openapi/_original/onedroid-ai-api-openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Agents connected to the Service act on your instructions, under your configuration and your credentials.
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
    llms_txt_url: https://onedroid.ai/llms.txt
    x-probed: https://onedroid.ai
  train_ai:
    stance: prohibited
    text: We do not sell your data and do not use it to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: onedroid-ai
provenance_date: '2026-11-10'
provider_name: onedroid-ai
provider_slug: onedroid-ai
slug: onedroid-ai-ai-preferences
source_date: '2026-11-10'
source_filename: onedroid-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://onedroid.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: onedroid-ai\naid: onedroid-ai\nurl: https://onedroid.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not sell your data and do not use it to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Agents connected to the Service act on your instructions, under your configuration and your credentials.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://onedroid.ai/llms.txt\n  x-probed: https://onedroid.ai\n"
source_yaml_url: https://artifacts.apis.io/onedroid-ai/ai-preferences/onedroid-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from onedroid-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Testing
- Automation
- End-to-End
---
