---
api_specs:
- filename: qfex-mds-asyncapi.yml
  format: yaml
  label: QFEX Market Data WebSocket (MDS)
  slug: qfex-market-data-websocket-mds
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/qfex/asyncapi/qfex-mds-asyncapi.yml
- filename: qfex-trade-asyncapi.yml
  format: yaml
  label: QFEX Trade WebSocket
  slug: qfex-trade-websocket
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/qfex/asyncapi/qfex-trade-asyncapi.yml
- filename: qfex-market-data-api-openapi.yml
  format: yaml
  label: Qfex Market Data API
  slug: qfex-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qfex/openapi/qfex-market-data-api-openapi.yml
- filename: qfex-pnl-api-openapi.yml
  format: yaml
  label: Qfex Pnl API
  slug: qfex-pnl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qfex/openapi/qfex-pnl-api-openapi.yml
- filename: qfex-user-api-openapi.yml
  format: yaml
  label: Qfex User API
  slug: qfex-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qfex/openapi/qfex-user-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Services for any purpose, including monitoring or copying any of the material on the Services.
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
    x-probed: https://www.qfex.com
  train_ai:
    stance: prohibited
    text: Use any content available on or via the Services, any portion thereof, or any output generated, for training or fine tuning any machine learning or artificial intelligence tool, software or platform.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Qfex
provenance_date: '2026-11-10'
provider_name: Qfex
provider_slug: qfex
slug: qfex-ai-preferences
source_date: '2026-11-10'
source_filename: qfex-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.qfex.com/legal/client-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Qfex\naid: qfex\nurl: https://docs.qfex.com/legal/client-agreement\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Use any content available on or via the Services, any portion thereof, or any output generated, for training\n    or fine tuning any machine learning or artificial intelligence tool, software or platform.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or\
  \ means to access the Services for any purpose,\n    including monitoring or copying any of the material on the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.qfex.com\n"
source_yaml_url: https://artifacts.apis.io/qfex/ai-preferences/qfex-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Qfex's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Trading
- Exchange
- Perpetual Futures
- Market Data
- WebSocket
- Foreign Exchange
- Commodities
- Stocks
- Financial Services
- CLI
- Fintech
- Real-Time
---
