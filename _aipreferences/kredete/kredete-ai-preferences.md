---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    x-probed: https://www.kredete.io
  train_ai:
    stance: prohibited
    text: scrape, reverse-engineer, or use the Services to build a competing product, or to train machine-learning models, except as expressly permitted
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Kredete
provenance_date: '2026-11-09'
provider_name: Kredete
provider_slug: kredete
slug: kredete-ai-preferences
source_date: '2026-11-09'
source_filename: kredete-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kredete.io/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kredete\naid: kredete\nurl: https://kredete.io/legal/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: scrape, reverse-engineer, or use the Services to build a competing product, or to train machine-learning\n    models, except as expressly permitted\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://www.kredete.io\n"
source_yaml_url: https://artifacts.apis.io/kredete/ai-preferences/kredete-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Kredete's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Financial Services
- Payments
- Remittances
- Cross-Border Payments
- Banking
- Credit
- Cards
- Savings
- Fintech
- Emerging Markets
- Africa
---
