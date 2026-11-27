---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated or programmatic method to extract data or output from the Service, including scraping, web harvesting, or web data extraction.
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
    x-probed: https://responsiv.ai
  train_ai:
    stance: allowed
    text: Responsiv shall be entitled to use Input to train and improve its algorithms and models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Responsiv
provenance_date: '2026-11-10'
provider_name: Responsiv
provider_slug: responsiv
slug: responsiv-ai-preferences
source_date: '2026-11-10'
source_filename: responsiv-ai-preferences.yml
source_heading: AI Preferences
source_page: https://responsiv.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Responsiv\naid: responsiv\nurl: https://responsiv.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Responsiv shall be entitled to use Input to train and improve its algorithms and models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated or programmatic method to extract data or output from the Service, including scraping,\n    web harvesting, or web data extraction.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://responsiv.ai\n"
source_yaml_url: https://artifacts.apis.io/responsiv/ai-preferences/responsiv-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Responsiv's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Application
- Regulatory Compliance
- RegTech
- Governance Risk and Compliance
- Legal Research
- Artificial Intelligence
- Financial Services
- Insurance
---
