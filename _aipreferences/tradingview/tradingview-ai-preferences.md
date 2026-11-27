---
api_specs:
- filename: tradingview-account-api-openapi.yml
  format: yaml
  label: TradingView Account API
  slug: tradingview-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingview/openapi/tradingview-account-api-openapi.yml
- filename: tradingview-authorization-api-openapi.yml
  format: yaml
  label: TradingView Authorization API
  slug: tradingview-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingview/openapi/tradingview-authorization-api-openapi.yml
- filename: tradingview-broker-configuration-api-openapi.yml
  format: yaml
  label: TradingView Broker Configuration API
  slug: tradingview-broker-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingview/openapi/tradingview-broker-configuration-api-openapi.yml
- filename: tradingview-data-integration-api-openapi.yml
  format: yaml
  label: TradingView Data Integration API
  slug: tradingview-data-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingview/openapi/tradingview-data-integration-api-openapi.yml
- filename: tradingview-data-permissions-api-openapi.yml
  format: yaml
  label: TradingView Data Permissions API
  slug: tradingview-data-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingview/openapi/tradingview-data-permissions-api-openapi.yml
- filename: tradingview-market-data-api-openapi.yml
  format: yaml
  label: TradingView Market Data API
  slug: tradingview-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingview/openapi/tradingview-market-data-api-openapi.yml
- filename: tradingview-trading-api-openapi.yml
  format: yaml
  label: TradingView Trading API
  slug: tradingview-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingview/openapi/tradingview-trading-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: AI Clients act on your behalf. When you connect an AI Client, you authorise it to use the MCP Server tools you approve with your TradingView account, through an access token issued to that AI Client.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: Section 3 licenses TradingView content and market data for display-only use and prohibits machine-driven processing.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.tradingview.com
  train_ai:
    stance: prohibited
    text: use any content, data, or market data obtained from TradingView or our services, including charts, indicators, scripts, publications, and output from AI Features, to train, fine-tune, test, or improve any artificial intelligence or machine-learning model
  train_genai:
    stance: prohibited
    text: use any data or content obtained through the MCP Server to train, fine-tune, evaluate, benchmark or otherwise develop or improve any artificial intelligence or machine-learning model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TradingView
provenance_date: '2026-11-10'
provider_name: TradingView
provider_slug: tradingview
slug: tradingview-ai-preferences
source_date: '2026-11-10'
source_filename: tradingview-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.tradingview.com/policies/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TradingView\naid: tradingview\nurl: https://www.tradingview.com/policies/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use any content, data, or market data obtained from TradingView or our services, including charts, indicators,\n    scripts, publications, and output from AI Features, to train, fine-tune, test, or improve any artificial intelligence\n    or machine-learning model\ntrain_genai:\n  stance: prohibited\n  text: use any data or content obtained through the MCP Server to train, fine-tune, evaluate, benchmark or otherwise\n    develop or improve any artificial\
  \ intelligence or machine-learning model\nai_use:\n  stance: prohibited\n  text: Section 3 licenses TradingView content and market data for display-only use and prohibits machine-driven\n    processing.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: AI Clients act on your behalf. When you connect an AI Client, you authorise it to use the MCP Server tools\n    you approve with your TradingView account, through an access token issued to that AI Client.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.tradingview.com\n"
source_yaml_url: https://artifacts.apis.io/tradingview/ai-preferences/tradingview-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from TradingView's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Charts
- Charting Library
- Financial Data
- Market Data
- Widgets
- Trading
- Fintech
- Embeddable Components
---
