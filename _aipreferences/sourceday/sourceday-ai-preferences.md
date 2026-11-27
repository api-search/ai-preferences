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
    x-probed: https://sourceday.com
  train_ai:
    stance: conditional
    text: Customer hereby grants to SourceDay a limited, nonexclusive, royalty-free, license to access and use the Customer Data (excluding Personal Data) to (i) provide, perform, improve and enhance the SaaS Services and for other development, diagnostic and corrective purposes
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sourceday
provenance_date: '2026-11-10'
provider_name: Sourceday
provider_slug: sourceday
slug: sourceday-ai-preferences
source_date: '2026-11-10'
source_filename: sourceday-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sourceday.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sourceday\naid: sourceday\nurl: https://sourceday.com/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer hereby grants to SourceDay a limited, nonexclusive, royalty-free, license to access and use the\n    Customer Data (excluding Personal Data) to (i) provide, perform, improve and enhance the SaaS Services and for\n    other development, diagnostic and corrective purposes\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text:\
  \ null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sourceday.com\n"
source_yaml_url: https://artifacts.apis.io/sourceday/ai-preferences/sourceday-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Sourceday's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Supply Chain
- Purchase Orders
- Supplier Management
- Procurement
- ERP Integration
- Manufacturing
- Software-as-a-Service
---
