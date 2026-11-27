---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, data mining tool, data gathering or extraction tool, or any other automated means, to access, collect, copy or record our Service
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
    x-probed: https://www.relevize.com
  train_ai:
    stance: conditional
    text: solely in de-identified form, to improve our products and services and for our other business purposes, such as data analysis, customer research, developing new products or features, and identifying usage trends (and we will own such de-identified data)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Relevize
provenance_date: '2026-11-10'
provider_name: Relevize
provider_slug: relevize
slug: relevize-ai-preferences
source_date: '2026-11-10'
source_filename: relevize-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.relevize.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Relevize\naid: relevize\nurl: https://www.relevize.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: solely in de-identified form, to improve our products and services and for our other business purposes,\n    such as data analysis, customer research, developing new products or features, and identifying usage trends\n    (and we will own such de-identified data)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper,\
  \ data mining tool, data gathering or extraction tool, or any other automated\n    means, to access, collect, copy or record our Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.relevize.com\n"
source_yaml_url: https://artifacts.apis.io/relevize/ai-preferences/relevize-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Relevize's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Partner Marketing
- Channel Marketing
- Market Development Funds
- MDF
- Partner Incentives
- Expense Management
- Payments
- Demand Generation
- Software-as-a-Service
---
