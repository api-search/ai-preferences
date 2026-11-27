---
api_specs:
- filename: zerodha-alerts-api-openapi.yml
  format: yaml
  label: Zerodha Alerts API
  slug: zerodha-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodha/openapi/zerodha-alerts-api-openapi.yml
- filename: zerodha-gtt-api-openapi.yml
  format: yaml
  label: Zerodha Gtt API
  slug: zerodha-gtt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodha/openapi/zerodha-gtt-api-openapi.yml
- filename: zerodha-orders-api-openapi.yml
  format: yaml
  label: Zerodha Orders API
  slug: zerodha-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodha/openapi/zerodha-orders-api-openapi.yml
- filename: zerodha-portfolio-api-openapi.yml
  format: yaml
  label: Zerodha Portfolio API
  slug: zerodha-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodha/openapi/zerodha-portfolio-api-openapi.yml
- filename: zerodha-session-api-openapi.yml
  format: yaml
  label: Zerodha Session API
  slug: zerodha-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodha/openapi/zerodha-session-api-openapi.yml
- filename: zerodha-trades-api-openapi.yml
  format: yaml
  label: Zerodha Trades API
  slug: zerodha-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodha/openapi/zerodha-trades-api-openapi.yml
- filename: zerodha-user-api-openapi.yml
  format: yaml
  label: Zerodha User API
  slug: zerodha-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zerodha/openapi/zerodha-user-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not in any way, extract, copy, scrape, or harvest market data from Kite Web, Kite Mobile, or any other Zerodha platform, except through interfaces and APIs officially provided and authorised by Zerodha under a valid subscription.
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
    x-probed: https://kite.trade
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
name: Zerodha
provenance_date: '2026-11-10'
provider_name: Zerodha
provider_slug: zerodha
slug: zerodha-ai-preferences
source_date: '2026-11-10'
source_filename: zerodha-ai-preferences.yml
source_heading: AI Preferences
source_page: https://zerodha.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zerodha\naid: zerodha\nurl: https://zerodha.com/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You shall not in any way, extract, copy, scrape, or harvest market data from Kite Web, Kite Mobile, or any\n    other Zerodha platform, except through interfaces and APIs officially provided and authorised by Zerodha under\n    a valid subscription.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://kite.trade\n"
source_yaml_url: https://artifacts.apis.io/zerodha/ai-preferences/zerodha-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Zerodha's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Finance
- Trading
- Fintech
---
