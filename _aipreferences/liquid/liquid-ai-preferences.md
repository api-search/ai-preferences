---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not “screen scrape” or otherwise use any automated means to access the Services or collect any information from the services, except to index the public-facing portions of the Services for a search engine.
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
    llms_txt_url: https://www.liquid.trade/llms.txt
    x-probed: https://tryliquid.xyz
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
name: Liquid
provenance_date: '2026-11-09'
provider_name: Liquid
provider_slug: liquid
slug: liquid-ai-preferences
source_date: '2026-11-09'
source_filename: liquid-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.liquid.trade/termsofservice
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Liquid\naid: liquid\nurl: https://www.liquid.trade/termsofservice\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not “screen scrape” or otherwise use any automated means to access the Services or collect any information\n    from the services, except to index the public-facing portions of the Services for a search engine.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n \
  \ aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.liquid.trade/llms.txt\n  x-probed: https://tryliquid.xyz\n"
source_yaml_url: https://artifacts.apis.io/liquid/ai-preferences/liquid-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Liquid's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Crypto Defi
- Trading
- Perpetual Futures
- Prediction Markets
- Fintech
- MCP
- Agentic Commerce
- OAuth
- Authentication
---
