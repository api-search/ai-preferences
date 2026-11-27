---
api_specs:
- filename: xeneta-air-api-openapi.yml
  format: yaml
  label: Xeneta Air API
  slug: xeneta-air-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xeneta/openapi/xeneta-air-api-openapi.yml
- filename: xeneta-ocean-api-openapi.yml
  format: yaml
  label: Xeneta Ocean API
  slug: xeneta-ocean-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xeneta/openapi/xeneta-ocean-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Not use any automatic services (robots, spiders, or indexation) or other ways of systematic use of the Information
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
    x-probed: https://www.xeneta.com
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
name: Xeneta
provenance_date: '2026-11-10'
provider_name: Xeneta
provider_slug: xeneta
slug: xeneta-ai-preferences
source_date: '2026-11-10'
source_filename: xeneta-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.xeneta.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Xeneta\naid: xeneta\nurl: https://www.xeneta.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Not use any automatic services (robots, spiders, or indexation) or other ways of systematic use of the Information\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.xeneta.com\n"
source_yaml_url: https://artifacts.apis.io/xeneta/ai-preferences/xeneta-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Xeneta's own page on 2026-11-10.
synthetic: false
tags:
- Freight
- Shipping
- Logistics
- Ocean Freight
- Air Freight
- Benchmarking
- Market Data
- Supply Chain
- Rates
- Emissions
---
