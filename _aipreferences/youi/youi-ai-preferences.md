---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: take any action that includes the use of any data accumulation tool, scraping, robot or spider to compile, disseminate, extract, process, monitor, or copy any web pages from our website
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
    x-probed: https://www.youi.com.au
  train_ai:
    stance: conditional
    text: take any action that includes the use of any data accumulation tool, scraping, robot or spider to compile, disseminate, extract, process, monitor, or copy any web pages from our website, whether for AI learning or other purposes, inclusive of any information, data, graphics or content contained within our website, without our prior written consent
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Youi
provenance_date: '2026-11-10'
provider_name: Youi
provider_slug: youi
slug: youi-ai-preferences
source_date: '2026-11-10'
source_filename: youi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.youi.com.au/documents/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Youi\naid: youi\nurl: https://www.youi.com.au/documents/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: take any action that includes the use of any data accumulation tool, scraping, robot or spider to compile,\n    disseminate, extract, process, monitor, or copy any web pages from our website, whether for AI learning or other\n    purposes, inclusive of any information, data, graphics or content contained within our website, without our\n    prior written consent\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: take any action that includes the use of any data accumulation tool, scraping, robot or spider to compile,\n    disseminate, extract, process, monitor, or copy any web pages from our website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.youi.com.au\n"
source_yaml_url: https://artifacts.apis.io/youi/ai-preferences/youi-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Youi's own page on 2026-11-10.
synthetic: false
tags:
- Insurance
- Australia
- Property and Casualty
- General Insurance
- Auto Insurance
- Home Insurance
- Business Insurance
- Compulsory Third Party
- Carrier
- Direct to Consumer
---
