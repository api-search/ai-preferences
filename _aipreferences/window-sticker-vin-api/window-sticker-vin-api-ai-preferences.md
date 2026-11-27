---
api_specs:
- filename: window-sticker-vin-api-sticker-api-openapi.yml
  format: yaml
  label: Window Sticker VIN API Sticker API
  slug: window-sticker-vin-api-sticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/window-sticker-vin-api/openapi/window-sticker-vin-api-sticker-api-openapi.yml
- filename: window-sticker-vin-api-vin-api-openapi.yml
  format: yaml
  label: Window Sticker VIN API Vin API
  slug: window-sticker-vin-api-vin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/window-sticker-vin-api/openapi/window-sticker-vin-api-vin-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'Don’t bulk-harvest them: no working through lists of VINs, and no scraping result pages for labels.'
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
    llms_txt_url: https://windowsticker.org/llms.txt
    x-probed: https://windowsticker.org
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
name: Window Sticker VIN API
provenance_date: '2026-11-10'
provider_name: Window Sticker VIN API
provider_slug: window-sticker-vin-api
slug: window-sticker-vin-api-ai-preferences
source_date: '2026-11-10'
source_filename: window-sticker-vin-api-ai-preferences.yml
source_heading: AI Preferences
source_page: https://windowsticker.org/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Window Sticker VIN API\naid: window-sticker-vin-api\nurl: https://windowsticker.org/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'Don’t bulk-harvest them: no working through lists of VINs, and no scraping result pages for labels.'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://windowsticker.org/llms.txt\n\
  \  x-probed: https://windowsticker.org\n"
source_yaml_url: https://artifacts.apis.io/window-sticker-vin-api/ai-preferences/window-sticker-vin-api-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Window Sticker VIN API's own page on 2026-11-10.
synthetic: false
tags:
- Automotive
- Vehicle Data
- VIN Decoding
- Monroney
- Window sticker
- Government open data
- Auto Retail
- Dealer tooling
---
