---
api_specs:
- filename: arroway-app-mcp.json
  format: json
  label: Arroway MCP API
  slug: arroway-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arroway-app/openapi/arroway-app-mcp.json
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Connecting an AI is handing it a key to write in your name.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: return it to the AIs you connected
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.arroway.app/llms.txt
    x-probed: https://arroway.app
  train_ai:
    stance: prohibited
    text: we do not use it to train any AI model.
  train_genai:
    stance: prohibited
    text: we do not use it to train any AI model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Arroway
provenance_date: '2026-11-09'
provider_name: Arroway
provider_slug: arroway-app
slug: arroway-app-ai-preferences
source_date: '2026-11-09'
source_filename: arroway-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.arroway.app/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arroway\naid: arroway-app\nurl: https://www.arroway.app/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: we do not use it to train any AI model.\ntrain_genai:\n  stance: prohibited\n  text: we do not use it to train any AI model.\nai_use:\n  stance: allowed\n  text: return it to the AIs you connected\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Connecting an AI is handing it a key to write in your name.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.arroway.app/llms.txt\n  x-probed: https://arroway.app\n"
source_yaml_url: https://artifacts.apis.io/arroway-app/ai-preferences/arroway-app-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Arroway's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Collaboration
- Memory
- Teamwork
- Automation
---
