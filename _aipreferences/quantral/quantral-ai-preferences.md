---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not scrape or harvest data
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
    llms_txt_url: https://quantral.com/llms.txt
    x-probed: https://quantral.com
  train_ai:
    stance: prohibited
    text: You may not use Third-Party Data to train, fine-tune, or evaluate any artificial intelligence or machine learning model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Quantral
provenance_date: '2026-11-10'
provider_name: Quantral
provider_slug: quantral
slug: quantral-ai-preferences
source_date: '2026-11-10'
source_filename: quantral-ai-preferences.yml
source_heading: AI Preferences
source_page: https://quantral.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Quantral\naid: quantral\nurl: https://quantral.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use Third-Party Data to train, fine-tune, or evaluate any artificial intelligence or machine\n    learning model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not scrape or harvest data\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://quantral.com/llms.txt\n  x-probed: https://quantral.com\n"
source_yaml_url: https://artifacts.apis.io/quantral/ai-preferences/quantral-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Quantral's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Finance
- Data
- Analytics
- Artificial Intelligence
---
