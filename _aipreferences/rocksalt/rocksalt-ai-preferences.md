---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automated means to access the Services except through interfaces or functionality expressly authorized by Rocksalt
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
    x-probed: https://www.rocksalt.ai
  train_ai:
    stance: conditional
    text: Rocksalt will not use Customer Data to train general-purpose artificial intelligence or machine-learning models for the benefit of other customers unless Customer expressly agrees otherwise in writing.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Rocksalt
provenance_date: '2026-11-10'
provider_name: Rocksalt
provider_slug: rocksalt
slug: rocksalt-ai-preferences
source_date: '2026-11-10'
source_filename: rocksalt-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rocksalt.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rocksalt\naid: rocksalt\nurl: https://www.rocksalt.ai/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Rocksalt will not use Customer Data to train general-purpose artificial intelligence or machine-learning\n    models for the benefit of other customers unless Customer expressly agrees otherwise in writing.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use automated means to access the Services except through interfaces or functionality\
  \ expressly authorized\n    by Rocksalt\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.rocksalt.ai\n"
source_yaml_url: https://artifacts.apis.io/rocksalt/ai-preferences/rocksalt-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Rocksalt's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketing
- Social Media
- Sales Enablement
- Content
- Customer Relationship Management (CRM)
- Artificial Intelligence
- Software-as-a-Service
---
