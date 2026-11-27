---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (e) engage in web scraping or data scraping on or related to the Service, including without limitation collection of information through any software that simulates human activity or any bot or web crawler.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://solve.io
  train_ai:
    stance: conditional
    text: 'Customer agrees Solve may additionally use Customer Data: (a) to maintain, evaluate, develop and improve its products and services'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Solve Data
provenance_date: '2026-11-10'
provider_name: Solve Data
provider_slug: solve-data
slug: solve-data-ai-preferences
source_date: '2026-11-10'
source_filename: solve-data-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.solve.io/legal-terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Solve Data\naid: solve-data\nurl: https://www.solve.io/legal-terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: 'Customer agrees Solve may additionally use Customer Data: (a) to maintain, evaluate, develop and improve\n    its products and services'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (e) engage in web scraping or data scraping on or related to the Service, including without limitation collection\n \
  \   of information through any software that simulates human activity or any bot or web crawler.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://solve.io\n"
source_yaml_url: https://artifacts.apis.io/solve-data/ai-preferences/solve-data-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Solve Data's own page on 2026-11-10.
synthetic: false
tags:
- Marketing Automation
- Software-as-a-Service
- Email Marketing
- Customer Engagement
- Content Creation
---
