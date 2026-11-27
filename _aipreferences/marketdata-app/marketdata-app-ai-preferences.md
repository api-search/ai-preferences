---
api_specs:
- filename: marketdata-app-indices-api-openapi.yml
  format: yaml
  label: Market Data Indices API
  slug: marketdata-app-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketdata-app/openapi/marketdata-app-indices-api-openapi.yml
- filename: marketdata-app-markets-api-openapi.yml
  format: yaml
  label: Market Data Markets API
  slug: marketdata-app-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketdata-app/openapi/marketdata-app-markets-api-openapi.yml
- filename: marketdata-app-options-api-openapi.yml
  format: yaml
  label: Market Data Options API
  slug: marketdata-app-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketdata-app/openapi/marketdata-app-options-api-openapi.yml
- filename: marketdata-app-stocks-api-openapi.yml
  format: yaml
  label: Market Data Stocks API
  slug: marketdata-app-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marketdata-app/openapi/marketdata-app-stocks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use automated tools to collect market data, such as prices, quotes, option chains or Greeks, from our website, the dashboard, the Sheets add-on or our web tools.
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
    llms_txt_url: https://www.marketdata.app/llms.txt
    x-probed: https://www.marketdata.app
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
name: Market Data
provenance_date: '2026-11-10'
provider_name: Market Data
provider_slug: marketdata-app
slug: marketdata-app-ai-preferences
source_date: '2026-11-10'
source_filename: marketdata-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.marketdata.app/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Market Data\naid: marketdata-app\nurl: https://www.marketdata.app/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use automated tools to collect market data, such as prices, quotes, option chains or Greeks,\n    from our website, the dashboard, the Sheets add-on or our web tools.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.marketdata.app/llms.txt\n  x-probed: https://www.marketdata.app\n"
source_yaml_url: https://artifacts.apis.io/marketdata-app/ai-preferences/marketdata-app-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Market Data's own page on 2026-11-10.
synthetic: false
tags:
- Market Data
- Financial Data
- Stocks
- Options
- Indices
- Real-Time Data
- Historical Data
- Quotes
---
