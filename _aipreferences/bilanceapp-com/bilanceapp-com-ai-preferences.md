---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: When you request changes through AI chat or a connected third-party application, you authorise Bilance to create, modify or delete supported records within the permissions you have granted.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services utilise artificial intelligence and automated algorithms to categorise transactions, generate financial summaries, and provide personalised insights.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.bilanceapp.com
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
name: Bilance
provenance_date: '2026-11-09'
provider_name: Bilance
provider_slug: bilanceapp-com
slug: bilanceapp-com-ai-preferences
source_date: '2026-11-09'
source_filename: bilanceapp-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bilanceapp.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bilance\naid: bilanceapp-com\nurl: https://www.bilanceapp.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services utilise artificial intelligence and automated algorithms to categorise transactions, generate\n    financial summaries, and provide personalised insights.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: When you request changes through AI chat or a connected third-party application, you authorise Bilance to\n    create,\
  \ modify or delete supported records within the permissions you have granted.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.bilanceapp.com\n"
source_yaml_url: https://artifacts.apis.io/bilanceapp-com/ai-preferences/bilanceapp-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Bilance's own page on 2026-11-09.
synthetic: false
tags:
- Finance
- Budgeting
- Banking
- Personal Finance
- Mobile App
---
