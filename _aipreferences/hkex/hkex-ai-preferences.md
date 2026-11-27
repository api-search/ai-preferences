---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any programmatic, scripted or other mechanical means to access this Website or any Information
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
    x-probed: https://www.hkex.com.hk
  train_ai:
    stance: prohibited
    text: You are not permitted to conduct, facilitate, enable, authorise or permit any text or data mining or web scraping in relation to this Website or any services provided via, or in relation to, this Website for any purpose, including the development, training, fine-tuning or validation of artificial intelligence (“AI”) systems or models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: HKEX
provenance_date: '2026-11-09'
provider_name: HKEX
provider_slug: hkex
slug: hkex-ai-preferences
source_date: '2026-11-09'
source_filename: hkex-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.hkex.com.hk/Global/Exchange/Terms-of-Use?sc_lang=en
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: HKEX\naid: hkex\nurl: https://www.hkex.com.hk/Global/Exchange/Terms-of-Use?sc_lang=en\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You are not permitted to conduct, facilitate, enable, authorise or permit any text or data mining or web\n    scraping in relation to this Website or any services provided via, or in relation to, this Website for any purpose,\n    including the development, training, fine-tuning or validation of artificial intelligence (“AI”) systems or\n    models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any programmatic, scripted or other mechanical means to access this Website or any Information\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.hkex.com.hk\n"
source_yaml_url: https://artifacts.apis.io/hkex/ai-preferences/hkex-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from HKEX's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Market Data
- Stocks
- Derivatives
- Exchange
- Real-Time
- Historical Data
- Order Book
- Reference Data
- IPO
---
