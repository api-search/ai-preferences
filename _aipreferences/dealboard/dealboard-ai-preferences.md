---
api_specs:
- filename: dealboard-openapi.yml
  format: yaml
  label: Dealboard API
  slug: dealboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dealboard/openapi/dealboard-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: lets you authorize an external AI assistant — such as ChatGPT, Claude, or another MCP-compatible client — to read and act on your workspace through scoped tools.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Authorizing a client instructs Dealboard to transmit responsive Customer Content to the AI provider you chose; that provider then handles the data under its own terms and privacy policy
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://getdealboard.com/llms.txt
    x-probed: https://getdealboard.com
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
name: Dealboard
provenance_date: '2026-11-09'
provider_name: Dealboard
provider_slug: dealboard
slug: dealboard-ai-preferences
source_date: '2026-11-09'
source_filename: dealboard-ai-preferences.yml
source_heading: AI Preferences
source_page: https://getdealboard.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dealboard\naid: dealboard\nurl: https://getdealboard.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Authorizing a client instructs Dealboard to transmit responsive Customer Content to the AI provider you\n    chose; that provider then handles the data under its own terms and privacy policy\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: lets you authorize an external AI assistant — such as ChatGPT, Claude, or another MCP-compatible\
  \ client\n    — to read and act on your workspace through scoped tools.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://getdealboard.com/llms.txt\n  x-probed: https://getdealboard.com\n"
source_yaml_url: https://artifacts.apis.io/dealboard/ai-preferences/dealboard-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Dealboard's own page on 2026-11-09.
synthetic: false
tags:
- Company
- CRM
- Sales
- Artificial Intelligence
- Integration
---
