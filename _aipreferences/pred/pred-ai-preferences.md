---
api_specs:
- filename: pred-authentication-api-openapi.yml
  format: yaml
  label: Pred Authentication API
  slug: pred-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pred/openapi/pred-authentication-api-openapi.yml
- filename: pred-market-discovery-api-openapi.yml
  format: yaml
  label: Pred Market Discovery API
  slug: pred-market-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pred/openapi/pred-market-discovery-api-openapi.yml
- filename: pred-orders-api-openapi.yml
  format: yaml
  label: Pred Orders API
  slug: pred-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pred/openapi/pred-orders-api-openapi.yml
- filename: pred-overview-api-openapi.yml
  format: yaml
  label: Pred Overview API
  slug: pred-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pred/openapi/pred-overview-api-openapi.yml
- filename: pred-portfolio-api-openapi.yml
  format: yaml
  label: Pred Portfolio API
  slug: pred-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pred/openapi/pred-portfolio-api-openapi.yml
- filename: pred-user-api-openapi.yml
  format: yaml
  label: Pred User API
  slug: pred-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pred/openapi/pred-user-api-openapi.yml
- filename: pred-websocket-api-openapi.yml
  format: yaml
  label: Pred WebSocket API
  slug: pred-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pred/openapi/pred-websocket-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Employ any automated data retrieval or indexing device, such as a robot, spider, crawler, or scraper, to harvest or index any portion of the App's content or to collect user information for any unauthorized or nefarious purpose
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.pred.app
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
name: Pred
provenance_date: '2026-11-10'
provider_name: Pred
provider_slug: pred
slug: pred-ai-preferences
source_date: '2026-11-10'
source_filename: pred-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pred.app/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pred\naid: pred\nurl: https://www.pred.app/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Employ any automated data retrieval or indexing device, such as a robot, spider, crawler, or scraper, to\n    harvest or index any portion of the App's content or to collect user information for any unauthorized or nefarious\n    purpose\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.pred.app\n"
source_yaml_url: https://artifacts.apis.io/pred/ai-preferences/pred-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Pred's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Prediction Markets
- Sports
- Trading
- Exchange
- Web3
- Blockchain
- Base
- USDC
- Real-Time
---
