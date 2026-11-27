---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: bypass any robot exclusion headers or other measures we take to restrict access to the Service or use any software, technology, or device to scrape, spider, or crawl the Service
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
    llms_txt_url: null
    x-probed: https://stocktrim.com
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
name: StockTrim
provenance_date: '2026-11-10'
provider_name: StockTrim
provider_slug: stocktrim
slug: stocktrim-ai-preferences
source_date: '2026-11-10'
source_filename: stocktrim-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.stocktrim.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: StockTrim\naid: stocktrim\nurl: https://www.stocktrim.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: bypass any robot exclusion headers or other measures we take to restrict access to the Service or use any\n    software, technology, or device to scrape, spider, or crawl the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://stocktrim.com\n"
source_yaml_url: https://artifacts.apis.io/stocktrim/ai-preferences/stocktrim-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from StockTrim's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Inventory
- Forecasting
- Supply Chain
- Software-as-a-Service
---
