---
api_specs:
- filename: fastballapi-com-basic-lookup-api-openapi.yml
  format: yaml
  label: fastballapi-com Basic lookup API
  slug: fastballapi-com-basic-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastballapi-com/openapi/fastballapi-com-basic-lookup-api-openapi.yml
- filename: fastballapi-com-multi-table-api-openapi.yml
  format: yaml
  label: fastballapi-com Multi Table API
  slug: fastballapi-com-multi-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastballapi-com/openapi/fastballapi-com-multi-table-api-openapi.yml
- filename: fastballapi-com-static-reference-api-openapi.yml
  format: yaml
  label: fastballapi-com Static reference API
  slug: fastballapi-com-static-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastballapi-com/openapi/fastballapi-com-static-reference-api-openapi.yml
- filename: fastballapi-com-stats-aggregation-api-openapi.yml
  format: yaml
  label: fastballapi-com Stats + aggregation API
  slug: fastballapi-com-stats-aggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastballapi-com/openapi/fastballapi-com-stats-aggregation-api-openapi.yml
- filename: fastballapi-com-time-series-api-openapi.yml
  format: yaml
  label: fastballapi-com Time Series API
  slug: fastballapi-com-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastballapi-com/openapi/fastballapi-com-time-series-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape the website or use automated access outside the API and MCP server
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: If you connect an AI app to FastballAPI , you let that app call the Service for you.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://fastballapi.com/llms.txt
    x-probed: https://fastballapi.com
  train_ai:
    stance: allowed
    text: and so are storing it, deriving values from it and using it for research or model training
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: fastballapi-com
provenance_date: '2026-11-09'
provider_name: fastballapi-com
provider_slug: fastballapi-com
slug: fastballapi-com-ai-preferences
source_date: '2026-11-09'
source_filename: fastballapi-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fastballapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: fastballapi-com\naid: fastballapi-com\nurl: https://fastballapi.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: and so are storing it, deriving values from it and using it for research or model training\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: If you connect an AI app to FastballAPI , you let that app call the Service for you.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape the website or use automated access outside the API and MCP server\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://fastballapi.com/llms.txt\n  x-probed: https://fastballapi.com\n"
source_yaml_url: https://artifacts.apis.io/fastballapi-com/ai-preferences/fastballapi-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from fastballapi-com's own page on 2026-11-09.
synthetic: false
tags:
- Baseball
- Sports
- Data
- MLB
---
