---
api_specs:
- filename: twelvedata-asyncapi.yml
  format: yaml
  label: Twelve Data WebSocket Streaming API
  slug: twelvedata-websocket-streaming-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/twelvedata/asyncapi/twelvedata-asyncapi.yml
- filename: twelvedata-core-data-api-openapi.yml
  format: yaml
  label: Twelve Data Core Data API
  slug: twelvedata-core-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-core-data-api-openapi.yml
- filename: twelvedata-fundamentals-api-openapi.yml
  format: yaml
  label: Twelve Data Fundamentals API
  slug: twelvedata-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-fundamentals-api-openapi.yml
- filename: twelvedata-reference-data-api-openapi.yml
  format: yaml
  label: Twelve Data Reference Data API
  slug: twelvedata-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-reference-data-api-openapi.yml
- filename: twelvedata-technical-indicators-api-openapi.yml
  format: yaml
  label: Twelve Data Technical Indicators API
  slug: twelvedata-technical-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-technical-indicators-api-openapi.yml
- filename: twelvedata-time-series-api-openapi.yml
  format: yaml
  label: Twelve Data Time Series API
  slug: twelvedata-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-time-series-api-openapi.yml
- filename: twelvedata-advanced-api-openapi.yml
  format: yaml
  label: Twelve Data Advanced API
  slug: twelvedata-advanced-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-advanced-api-openapi.yml
- filename: twelvedata-analysis-api-openapi.yml
  format: yaml
  label: Twelve Data Analysis API
  slug: twelvedata-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-analysis-api-openapi.yml
- filename: twelvedata-currencies-api-openapi.yml
  format: yaml
  label: Twelve Data Currencies API
  slug: twelvedata-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-currencies-api-openapi.yml
- filename: twelvedata-market-data-api-openapi.yml
  format: yaml
  label: Twelve Data Market Data API
  slug: twelvedata-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-market-data-api-openapi.yml
- filename: twelvedata-money-market-funds-api-openapi.yml
  format: yaml
  label: Twelve Data Money Market Funds API
  slug: twelvedata-money-market-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-money-market-funds-api-openapi.yml
- filename: twelvedata-mutual-funds-api-openapi.yml
  format: yaml
  label: Twelve Data Mutual Funds API
  slug: twelvedata-mutual-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-mutual-funds-api-openapi.yml
- filename: twelvedata-regulatory-api-openapi.yml
  format: yaml
  label: Twelve Data Regulatory API
  slug: twelvedata-regulatory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-regulatory-api-openapi.yml
- filename: twelvedata-technical-indicator-api-openapi.yml
  format: yaml
  label: Twelve Data Technical Indicator API
  slug: twelvedata-technical-indicator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-technical-indicator-api-openapi.yml
- filename: twelvedata-etfs-api-openapi.yml
  format: yaml
  label: Twelve Data Etfs API
  slug: twelvedata-etfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/twelvedata/openapi/twelvedata-etfs-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated tools to exceed API Rate Limits or create excessive load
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
    content_signals: true
    llms_txt_url: https://twelvedata.com/llms.txt
    x-probed: https://twelvedata.com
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
name: Twelve Data
provenance_date: '2026-11-10'
provider_name: Twelve Data
provider_slug: twelvedata
slug: twelvedata-ai-preferences
source_date: '2026-11-10'
source_filename: twelvedata-ai-preferences.yml
source_heading: AI Preferences
source_page: https://twelvedata.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Twelve Data\naid: twelvedata\nurl: https://twelvedata.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated tools to exceed API Rate Limits or create excessive load\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://twelvedata.com/llms.txt\n  x-probed: https://twelvedata.com\n"
source_yaml_url: https://artifacts.apis.io/twelvedata/ai-preferences/twelvedata-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Twelve Data's own page on 2026-11-10.
synthetic: false
tags:
- Market Data
- Financial Data
- Stocks
- Foreign Exchange
- Cryptocurrency
- Real-Time Data
- Technical Indicators
- Fundamentals
- Real-Time
---
