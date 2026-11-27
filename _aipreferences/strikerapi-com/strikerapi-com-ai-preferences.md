---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape the website or use automated access outside the API and MCP server
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: If you connect an AI app to StrikerAPI , you let that app call the Service for you.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://strikerapi.com/llms.txt
    x-probed: https://strikerapi.com
  train_ai:
    stance: allowed
    text: using it for research or model training
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: strikerapi-com
provenance_date: '2026-11-10'
provider_name: strikerapi-com
provider_slug: strikerapi-com
slug: strikerapi-com-ai-preferences
source_date: '2026-11-10'
source_filename: strikerapi-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://strikerapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: strikerapi-com\naid: strikerapi-com\nurl: https://strikerapi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: using it for research or model training\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: If you connect an AI app to StrikerAPI , you let that app call the Service for you.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape the website or use automated access outside the API and MCP server\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://strikerapi.com/llms.txt\n  x-probed: https://strikerapi.com\n"
source_yaml_url: https://artifacts.apis.io/strikerapi-com/ai-preferences/strikerapi-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from strikerapi-com's own page on 2026-11-10.
synthetic: false
tags:
- Soccer
- Sports Data
- Odds
- Statistics
---
