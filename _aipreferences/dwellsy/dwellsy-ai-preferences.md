---
api_specs:
- filename: dwellsy-address-api-openapi.yml
  format: yaml
  label: Dwellsy Address API
  slug: dwellsy-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwellsy/openapi/dwellsy-address-api-openapi.yml
- filename: dwellsy-history-api-openapi.yml
  format: yaml
  label: Dwellsy History API
  slug: dwellsy-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwellsy/openapi/dwellsy-history-api-openapi.yml
- filename: dwellsy-pricing-api-openapi.yml
  format: yaml
  label: Dwellsy Pricing API
  slug: dwellsy-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwellsy/openapi/dwellsy-pricing-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not create or use any program, tags, markers, bots, mousetraps, highjackers or other similar computer routines or sub-routines to automatically access or manipulate the Service;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: including for model training, model improvement, inference, automated analytics, classification, ranking, search, and AI-powered products and services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://dwellsy.com
  train_ai:
    stance: allowed
    text: you authorize Dwellsy to use, process, and incorporate such content and data — including any listing information, pricing data, fees, availability, and associated metadata — in artificial intelligence and machine learning systems, including for model training
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Dwellsy
provenance_date: '2026-11-09'
provider_name: Dwellsy
provider_slug: dwellsy
slug: dwellsy-ai-preferences
source_date: '2026-11-09'
source_filename: dwellsy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://dwellsy.com/pages/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dwellsy\naid: dwellsy\nurl: https://dwellsy.com/pages/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: you authorize Dwellsy to use, process, and incorporate such content and data — including any listing information,\n    pricing data, fees, availability, and associated metadata — in artificial intelligence and machine learning\n    systems, including for model training\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: including for model training, model improvement, inference, automated analytics, classification, ranking,\n    search, and AI-powered\
  \ products and services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You shall not create or use any program, tags, markers, bots, mousetraps, highjackers or other similar computer\n    routines or sub-routines to automatically access or manipulate the Service;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://dwellsy.com\n"
source_yaml_url: https://artifacts.apis.io/dwellsy/ai-preferences/dwellsy-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Dwellsy's own page on 2026-11-09.
synthetic: false
tags:
- Company
---
