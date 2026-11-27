---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use any robot, spider, scraper, deep link, or other similar automated data gathering or extraction tools, program, algorithm, or methodology to access, acquire, copy, or monitor the Platform, without NPM’s prior express written consent
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Artificial intelligence, machine learning, large language model, and similar tools or functionalities are subject to the AI Terms at https://www.nasdaqprivatemarket.com/ai-terms-of-use
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.nasdaqprivatemarket.com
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
name: Nasdaq Private Market
provenance_date: '2026-11-10'
provider_name: Nasdaq Private Market
provider_slug: nasdaq-private-market
slug: nasdaq-private-market-ai-preferences
source_date: '2026-11-10'
source_filename: nasdaq-private-market-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nasdaqprivatemarket.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nasdaq Private Market\naid: nasdaq-private-market\nurl: https://www.nasdaqprivatemarket.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Artificial intelligence, machine learning, large language model, and similar tools or functionalities are\n    subject to the AI Terms at https://www.nasdaqprivatemarket.com/ai-terms-of-use\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use any robot, spider, scraper, deep link, or other similar\
  \ automated data gathering or extraction tools,\n    program, algorithm, or methodology to access, acquire, copy, or monitor the Platform, without NPM’s prior express\n    written consent\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.nasdaqprivatemarket.com\n"
source_yaml_url: https://artifacts.apis.io/nasdaq-private-market/ai-preferences/nasdaq-private-market-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Nasdaq Private Market's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Private Markets
- Secondary Market
- Market Data
- Financial Services
- Valuation
- Pre-IPO Equity
- Capital Markets
---
