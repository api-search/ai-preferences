---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Requests made by AI tools count against your plan like any other API request.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: send data returned to you to the provider of the AI model only to process your own requests.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://mboum.com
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
name: Mboum
provenance_date: '2026-11-10'
provider_name: Mboum
provider_slug: mboum
slug: mboum-ai-preferences
source_date: '2026-11-10'
source_filename: mboum-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mboum.com/pages/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mboum\naid: mboum\nurl: https://mboum.com/pages/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: send data returned to you to the provider of the AI model only to process your own requests.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Requests made by AI tools count against your plan like any other API request.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n \
  \ ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://mboum.com\n"
source_yaml_url: https://artifacts.apis.io/mboum/ai-preferences/mboum-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Mboum's own page on 2026-11-10.
synthetic: false
tags:
- Stocks
- Stock Market
- Options
- options market
- Trading
- Quotes
- Market Data
- Technical Indicators
- SEC Filings
- Insider Trading
- IPO
- Dividends
- Earnings
- Historical Data
- Screener
- Cryptocurrency
---
