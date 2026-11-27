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
    x-probed: https://www.kevala.com
  train_ai:
    stance: conditional
    text: Customer hereby grants to Kevala a non-exclusive, royalty-free, worldwide license to use customer data for the purposes of (a)facilitating access to and use of Kevala's Platform; (b) providing the services under the Order Form; and (c) assessing, testing, deploying, and using such customer data
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Kevala
provenance_date: '2026-11-09'
provider_name: Kevala
provider_slug: kevala
slug: kevala-ai-preferences
source_date: '2026-11-09'
source_filename: kevala-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.kevala.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kevala\naid: kevala\nurl: https://www.kevala.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer hereby grants to Kevala a non-exclusive, royalty-free, worldwide license to use customer data for\n    the purposes of (a)facilitating access to and use of Kevala's Platform; (b) providing the services under the\n    Order Form; and (c) assessing, testing, deploying, and using such customer data\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.kevala.com\n"
source_yaml_url: https://artifacts.apis.io/kevala/ai-preferences/kevala-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Kevala's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Energy
- Electricity
- Electric Grid
- Grid Analytics
- Distributed Energy Resources
- Utilities
- Geospatial
- Analytics
- Carbon Accounting
- Electric Vehicles
- Sustainability
---
