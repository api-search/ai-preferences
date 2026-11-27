---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: attempt or undertake any activity involving text or data mining, web scraping or the use of any bot, spider, scraper or automated device, program, tool, algorithm, code, process or methodology to access, obtain, copy, monitor or republish any portion of the data visible on or used by the Website, App or Services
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
    x-probed: https://www.zapmap.com
  train_ai:
    stance: prohibited
    text: attempt or undertake any activity involving text or data mining, web scraping or the use of any bot, spider, scraper or automated device
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Zapmap
provenance_date: '2026-11-10'
provider_name: Zapmap
provider_slug: zapmap
slug: zapmap-ai-preferences
source_date: '2026-11-10'
source_filename: zapmap-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.zapmap.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zapmap\naid: zapmap\nurl: https://www.zapmap.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: attempt or undertake any activity involving text or data mining, web scraping or the use of any bot, spider,\n    scraper or automated device\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: attempt or undertake any activity involving text or data mining, web scraping or the use of any bot, spider,\n    scraper or automated\
  \ device, program, tool, algorithm, code, process or methodology to access, obtain, copy,\n    monitor or republish any portion of the data visible on or used by the Website, App or Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.zapmap.com\n"
source_yaml_url: https://artifacts.apis.io/zapmap/ai-preferences/zapmap-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Zapmap's own page on 2026-11-10.
synthetic: false
tags:
- Energy
- United Kingdom
- EV Charging
- Electric Vehicles
- Charge Point Data
- Mobility
- Open Data
- Utilities
- Payments
- Route Planning
---
