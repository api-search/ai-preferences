---
api_specs:
- filename: stat-api-com-dfs-api-openapi.yml
  format: yaml
  label: stat-api-com DFS API
  slug: stat-api-com-dfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-dfs-api-openapi.yml
- filename: stat-api-com-mlb-api-openapi.yml
  format: yaml
  label: stat-api-com MLB API
  slug: stat-api-com-mlb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-mlb-api-openapi.yml
- filename: stat-api-com-nba-api-openapi.yml
  format: yaml
  label: stat-api-com NBA API
  slug: stat-api-com-nba-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-nba-api-openapi.yml
- filename: stat-api-com-nfl-api-openapi.yml
  format: yaml
  label: stat-api-com NFL API
  slug: stat-api-com-nfl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-nfl-api-openapi.yml
- filename: stat-api-com-nhl-api-openapi.yml
  format: yaml
  label: stat-api-com NHL API
  slug: stat-api-com-nhl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-nhl-api-openapi.yml
- filename: stat-api-com-pga-api-openapi.yml
  format: yaml
  label: stat-api-com PGA API
  slug: stat-api-com-pga-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-pga-api-openapi.yml
- filename: stat-api-com-reference-api-openapi.yml
  format: yaml
  label: stat-api-com Reference API
  slug: stat-api-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stat-api-com/openapi/stat-api-com-reference-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape the Service, or extract Data in a manner designed to bypass the API, your record quota, or your license
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You may not give any User access to the Data, to your API Key, or to any application, model, service, or output that relies on the Data.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://stat-api.com/llms.txt
    x-probed: https://stat-api.com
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
name: stat-api-com
provenance_date: '2026-11-10'
provider_name: stat-api-com
provider_slug: stat-api-com
slug: stat-api-com-ai-preferences
source_date: '2026-11-10'
source_filename: stat-api-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://stat-api.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: stat-api-com\naid: stat-api-com\nurl: https://stat-api.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may not give any User access to the Data, to your API Key, or to any application, model, service, or\n    output that relies on the Data.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape the Service, or extract Data in a manner designed to bypass the API, your record quota, or your license\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://stat-api.com/llms.txt\n  x-probed: https://stat-api.com\n"
source_yaml_url: https://artifacts.apis.io/stat-api-com/ai-preferences/stat-api-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from stat-api-com's own page on 2026-11-10.
synthetic: false
tags:
- Sports
- Data
- DFS
- Fantasy
---
