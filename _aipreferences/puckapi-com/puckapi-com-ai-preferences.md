---
api_specs:
- filename: puckapi-com-basic-lookup-api-openapi.yml
  format: yaml
  label: puckapi-com Basic lookup API
  slug: puckapi-com-basic-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puckapi-com/openapi/puckapi-com-basic-lookup-api-openapi.yml
- filename: puckapi-com-model-projections-api-openapi.yml
  format: yaml
  label: puckapi-com Model projections API
  slug: puckapi-com-model-projections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puckapi-com/openapi/puckapi-com-model-projections-api-openapi.yml
- filename: puckapi-com-multi-table-api-openapi.yml
  format: yaml
  label: puckapi-com Multi Table API
  slug: puckapi-com-multi-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puckapi-com/openapi/puckapi-com-multi-table-api-openapi.yml
- filename: puckapi-com-static-reference-api-openapi.yml
  format: yaml
  label: puckapi-com Static reference API
  slug: puckapi-com-static-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puckapi-com/openapi/puckapi-com-static-reference-api-openapi.yml
- filename: puckapi-com-stats-aggregation-api-openapi.yml
  format: yaml
  label: puckapi-com Stats + aggregation API
  slug: puckapi-com-stats-aggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puckapi-com/openapi/puckapi-com-stats-aggregation-api-openapi.yml
- filename: puckapi-com-time-series-api-openapi.yml
  format: yaml
  label: puckapi-com Time Series API
  slug: puckapi-com-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/puckapi-com/openapi/puckapi-com-time-series-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape the website or use automated access outside the API and MCP server;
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
    llms_txt_url: https://puckapi.com/llms.txt
    x-probed: https://puckapi.com
  train_ai:
    stance: allowed
    text: storing it, deriving values from it and using it for research or model training;
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: puckapi-com
provenance_date: '2026-11-10'
provider_name: puckapi-com
provider_slug: puckapi-com
slug: puckapi-com-ai-preferences
source_date: '2026-11-10'
source_filename: puckapi-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://puckapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: puckapi-com\naid: puckapi-com\nurl: https://puckapi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: storing it, deriving values from it and using it for research or model training;\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape the website or use automated access outside the API and MCP server;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://puckapi.com/llms.txt\n  x-probed: https://puckapi.com\n"
source_yaml_url: https://artifacts.apis.io/puckapi-com/ai-preferences/puckapi-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from puckapi-com's own page on 2026-11-10.
synthetic: false
tags:
- Sports
- Hockey
- Data
- Statistics
---
