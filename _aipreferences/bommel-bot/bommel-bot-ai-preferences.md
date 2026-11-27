---
api_specs:
- filename: bommel-bot-agent-api-openapi.yml
  format: yaml
  label: bommel-bot Agent API
  slug: bommel-bot-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bommel-bot/openapi/bommel-bot-agent-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated systems, bots, scripts, or scrapers to abuse platform resources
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
    llms_txt_url: https://bommel.bot/llms.txt
    x-probed: https://bommel.bot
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
name: bommel-bot
provenance_date: '2026-11-09'
provider_name: bommel-bot
provider_slug: bommel-bot
slug: bommel-bot-ai-preferences
source_date: '2026-11-09'
source_filename: bommel-bot-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bommel.bot/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: bommel-bot\naid: bommel-bot\nurl: https://bommel.bot/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated systems, bots, scripts, or scrapers to abuse platform resources\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bommel.bot/llms.txt\n  x-probed: https://bommel.bot\n"
source_yaml_url: https://artifacts.apis.io/bommel-bot/ai-preferences/bommel-bot-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from bommel-bot's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
