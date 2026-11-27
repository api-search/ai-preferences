---
api_specs:
- filename: tiingo-boats-api-openapi.yml
  format: yaml
  label: Tiingo BOATS API
  slug: tiingo-boats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiingo/openapi/tiingo-boats-api-openapi.yml
- filename: tiingo-corporate-actions-api-openapi.yml
  format: yaml
  label: Tiingo Corporate Actions API
  slug: tiingo-corporate-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiingo/openapi/tiingo-corporate-actions-api-openapi.yml
- filename: tiingo-crypto-api-openapi.yml
  format: yaml
  label: Tiingo Crypto API
  slug: tiingo-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiingo/openapi/tiingo-crypto-api-openapi.yml
- filename: tiingo-crypto-yield-api-openapi.yml
  format: yaml
  label: Tiingo Crypto Yield API
  slug: tiingo-crypto-yield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiingo/openapi/tiingo-crypto-yield-api-openapi.yml
- filename: tiingo-end-of-day-api-openapi.yml
  format: yaml
  label: Tiingo End Of Day API
  slug: tiingo-end-of-day-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiingo/openapi/tiingo-end-of-day-api-openapi.yml
- filename: tiingo-equity-realtime-api-openapi.yml
  format: yaml
  label: Tiingo Equity Realtime API
  slug: tiingo-equity-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiingo/openapi/tiingo-equity-realtime-api-openapi.yml
- filename: tiingo-forex-api-openapi.yml
  format: yaml
  label: Tiingo Forex API
  slug: tiingo-forex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiingo/openapi/tiingo-forex-api-openapi.yml
- filename: tiingo-fund-fees-api-openapi.yml
  format: yaml
  label: Tiingo Fund Fees API
  slug: tiingo-fund-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiingo/openapi/tiingo-fund-fees-api-openapi.yml
- filename: tiingo-fundamentals-api-openapi.yml
  format: yaml
  label: Tiingo Fundamentals API
  slug: tiingo-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiingo/openapi/tiingo-fundamentals-api-openapi.yml
- filename: tiingo-iex-api-openapi.yml
  format: yaml
  label: Tiingo IEX API
  slug: tiingo-iex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiingo/openapi/tiingo-iex-api-openapi.yml
- filename: tiingo-news-api-openapi.yml
  format: yaml
  label: Tiingo News API
  slug: tiingo-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiingo/openapi/tiingo-news-api-openapi.yml
- filename: tiingo-small-exchange-api-openapi.yml
  format: yaml
  label: Tiingo Small Exchange API
  slug: tiingo-small-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiingo/openapi/tiingo-small-exchange-api-openapi.yml
- filename: tiingo-utilities-api-openapi.yml
  format: yaml
  label: Tiingo Utilities API
  slug: tiingo-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiingo/openapi/tiingo-utilities-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Make any automated use of Company Properties
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: 'This use is permitted provided that: (i) the model is run by an Approved Inference Provider'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.tiingo.com/llms.txt
    x-probed: https://www.tiingo.com
  train_ai:
    stance: conditional
    text: You shall not use Tiingo Data, information derived from Tiingo Data, or Derived Products to create, train, fine-tune, distill, or otherwise improve any artificial intelligence or machine learning model or system, except as expressly permitted
  train_genai:
    stance: conditional
    text: using Tiingo Data, information derived from Tiingo Data, or Derived Products to create, train, fine-tune, distill, or otherwise improve any Generative Model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Tiingo
provenance_date: '2026-11-10'
provider_name: Tiingo
provider_slug: tiingo
slug: tiingo-ai-preferences
source_date: '2026-11-10'
source_filename: tiingo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.tiingo.com/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tiingo\naid: tiingo\nurl: https://www.tiingo.com/tos/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: You shall not use Tiingo Data, information derived from Tiingo Data, or Derived Products to create, train,\n    fine-tune, distill, or otherwise improve any artificial intelligence or machine learning model or system, except\n    as expressly permitted\ntrain_genai:\n  stance: conditional\n  text: using Tiingo Data, information derived from Tiingo Data, or Derived Products to create, train, fine-tune,\n    distill, or otherwise improve any Generative Model\nai_use:\n\
  \  stance: conditional\n  text: 'This use is permitted provided that: (i) the model is run by an Approved Inference Provider'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Make any automated use of Company Properties\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.tiingo.com/llms.txt\n  x-probed: https://www.tiingo.com\n"
source_yaml_url: https://artifacts.apis.io/tiingo/ai-preferences/tiingo-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Tiingo's own page on 2026-11-10.
synthetic: false
tags:
- Fintech
- Market Data
- Stocks
- Cryptocurrency
- Foreign Exchange
- News
- Fundamentals
- WebSocket
- Real-Time
- Financial Data
---
