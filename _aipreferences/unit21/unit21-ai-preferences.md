---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (e) engage in web scraping or data scraping on or related to the Services, including without limitation collection of information through any software that simulates human activity or any bot or web crawler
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
    llms_txt_url: https://www.unit21.ai/llms.txt
    x-probed: https://www.unit21.ai
  train_ai:
    stance: conditional
    text: a license to use and analyze the Customer Data for purposes of improving the Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Unit21
provenance_date: '2026-11-10'
provider_name: Unit21
provider_slug: unit21
slug: unit21-ai-preferences
source_date: '2026-11-10'
source_filename: unit21-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.unit21.ai/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Unit21\naid: unit21\nurl: https://www.unit21.ai/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: a license to use and analyze the Customer Data for purposes of improving the Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (e) engage in web scraping or data scraping on or related to the Services, including without limitation\n    collection of information through any software that simulates human activity or any bot or web crawler\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.unit21.ai/llms.txt\n  x-probed: https://www.unit21.ai\n"
source_yaml_url: https://artifacts.apis.io/unit21/ai-preferences/unit21-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Unit21's own page on 2026-11-10.
synthetic: false
tags:
- Fraud Prevention
- AML
- Compliance
- Fintech
- Transaction Monitoring
- Risk Management
- SAR
- Financial Crime
- Suspicious Activity Reports
---
