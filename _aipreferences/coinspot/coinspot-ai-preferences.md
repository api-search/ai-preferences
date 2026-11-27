---
api_specs:
- filename: coinspot-public-api-api-openapi.yml
  format: yaml
  label: CoinSpot Public API
  slug: coinspot-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinspot/openapi/coinspot-public-api-api-openapi.yml
- filename: coinspot-read-only-api-api-openapi.yml
  format: yaml
  label: CoinSpot Read Only API
  slug: coinspot-read-only-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinspot/openapi/coinspot-read-only-api-api-openapi.yml
- filename: coinspot-trading-api-api-openapi.yml
  format: yaml
  label: CoinSpot Trading API
  slug: coinspot-trading-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinspot/openapi/coinspot-trading-api-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use systematic, repetitive or other related methods which are designed to generate or obtain repetitive and repeated amounts of data or other information from or to the Platform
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
    x-probed: https://www.coinspot.com.au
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
name: CoinSpot
provenance_date: '2026-11-09'
provider_name: CoinSpot
provider_slug: coinspot
slug: coinspot-ai-preferences
source_date: '2026-11-09'
source_filename: coinspot-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.coinspot.com.au/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CoinSpot\naid: coinspot\nurl: https://www.coinspot.com.au/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use systematic, repetitive or other related methods which are designed to generate or obtain repetitive\n    and repeated amounts of data or other information from or to the Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.coinspot.com.au\n"
source_yaml_url: https://artifacts.apis.io/coinspot/ai-preferences/coinspot-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CoinSpot's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cryptocurrency
- Exchange
- Trading
- Australia
- Bitcoin
- Market Data
---
