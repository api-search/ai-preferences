---
api_specs:
- filename: steadyapi-collection.json
  format: json
  label: SteadyAPI
  slug: steadyapi
  spec_type: Postman
  url: https://artifacts.apis.io/steadyapi/postman/steadyapi-collection.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: You may connect your API key to AI assistants and agents that you use, including through the SteadyAPI MCP server
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You may connect your API key to AI assistants and agents that you use, including through the SteadyAPI MCP server, and send data returned to you to the provider of the AI model to process your own requests.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://steadyapi.com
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
name: SteadyAPI
provenance_date: '2026-11-10'
provider_name: SteadyAPI
provider_slug: steadyapi
slug: steadyapi-ai-preferences
source_date: '2026-11-10'
source_filename: steadyapi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://steadyapi.com/pages/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SteadyAPI\naid: steadyapi\nurl: https://steadyapi.com/pages/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You may connect your API key to AI assistants and agents that you use, including through the SteadyAPI MCP\n    server, and send data returned to you to the provider of the AI model to process your own requests.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: You may connect your API key to AI assistants and agents that you\
  \ use, including through the SteadyAPI MCP\n    server\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://steadyapi.com\n"
source_yaml_url: https://artifacts.apis.io/steadyapi/ai-preferences/steadyapi-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from SteadyAPI's own page on 2026-11-10.
synthetic: false
tags:
- Data
- Finance
- Stock Market
- Social Media
- Reddit
- Data as a Service
- Web Data
- Alternative Data
---
