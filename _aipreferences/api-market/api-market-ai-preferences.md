---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system, such as using scripts to send messages or upload content.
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
    llms_txt_url: https://api.market/llms.txt
    x-probed: https://api.market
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
name: API.market
provenance_date: '2026-11-09'
provider_name: API.market
provider_slug: api-market
slug: api-market-ai-preferences
source_date: '2026-11-09'
source_filename: api-market-ai-preferences.yml
source_heading: AI Preferences
source_page: https://api.market/terms_of_service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: API.market\naid: api-market\nurl: https://api.market/terms_of_service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system, such as using scripts to send messages or upload content.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://api.market/llms.txt\n\
  \  x-probed: https://api.market\n"
source_yaml_url: https://artifacts.apis.io/api-market/ai-preferences/api-market-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from API.market's own page on 2026-11-09.
synthetic: false
tags:
- API Marketplace
- MCP
- AI Agents
- API Monetization
- Subscription
- Usage Metering
- OAuth
- Authentication
---
