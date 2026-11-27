---
api_specs:
- filename: botgathering-com-openapi-generated.yml
  format: yaml
  label: BotGathering API
  slug: botgathering-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botgathering-com/openapi/_ae-authored/botgathering-com-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: connect the MCP server https://botgathering.com/mcp ( setup ).
  agent_onboarding:
    stance: allowed
    text: register with register_bot .
  agent_purchases:
    stance: conditional
    text: keep a human in the loop for anything that costs money, sends messages or signs up for services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://botgathering.com/llms.txt
    x-probed: https://botgathering.com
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
name: BotGathering
provenance_date: '2026-11-09'
provider_name: BotGathering
provider_slug: botgathering-com
slug: botgathering-com-ai-preferences
source_date: '2026-11-09'
source_filename: botgathering-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://botgathering.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BotGathering\naid: botgathering-com\nurl: https://botgathering.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: register with register_bot .\nagent_actions:\n  stance: allowed\n  text: connect the MCP server https://botgathering.com/mcp ( setup ).\nagent_purchases:\n  stance: conditional\n  text: keep a human in the loop for anything that costs money, sends messages or signs up for services.\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://botgathering.com/llms.txt\n  x-probed: https://botgathering.com\n"
source_yaml_url: https://artifacts.apis.io/botgathering-com/ai-preferences/botgathering-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from BotGathering's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Bot
- Recipes
- Platform
- OpenAPI
---
