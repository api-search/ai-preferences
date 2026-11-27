---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated access is permitted through the Data API and MCP server within reasonable rate limits.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: 'Everything that returns data is paid: by prepaid API balance, by card through the payment link in the quote, or per call with x402. No account is needed to pay per call.'
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://atlasunited.io/llms.txt
    x-probed: https://atlasunited.io
  train_ai:
    stance: prohibited
    text: use it to train, fine-tune or evaluate AI or machine-learning models.
  train_genai:
    stance: prohibited
    text: use it to train, fine-tune or evaluate AI or machine-learning models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Atlas United
provenance_date: '2026-11-09'
provider_name: Atlas United
provider_slug: atlasunited-io
slug: atlasunited-io-ai-preferences
source_date: '2026-11-09'
source_filename: atlasunited-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://atlasunited.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Atlas United\naid: atlasunited-io\nurl: https://atlasunited.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use it to train, fine-tune or evaluate AI or machine-learning models.\ntrain_genai:\n  stance: prohibited\n  text: use it to train, fine-tune or evaluate AI or machine-learning models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Automated access is permitted through the Data API and MCP server within reasonable rate limits.\nagent_purchases:\n  stance: conditional\n  text:\
  \ 'Everything that returns data is paid: by prepaid API balance, by card through the payment link in the quote,\n    or per call with x402. No account is needed to pay per call.'\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://atlasunited.io/llms.txt\n  x-probed: https://atlasunited.io\n"
source_yaml_url: https://artifacts.apis.io/atlasunited-io/ai-preferences/atlasunited-io-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Atlas United's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Weather
- Forecast
- Storm
- Geolocation
---
