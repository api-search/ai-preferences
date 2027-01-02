---
api_specs:
- filename: the-open-movie-database-search-api-openapi.yml
  format: yaml
  label: The Open Movie Database Search API
  slug: the-open-movie-database-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-search-api-openapi.yml
- filename: the-open-movie-database-search-parameter-api-openapi.yml
  format: yaml
  label: The Open Movie Database Search Parameter API
  slug: the-open-movie-database-search-parameter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-search-parameter-api-openapi.yml
- filename: the-open-movie-database-title-parameter-api-openapi.yml
  format: yaml
  label: The Open Movie Database Title Parameter API
  slug: the-open-movie-database-title-parameter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-title-parameter-api-openapi.yml
- filename: the-open-movie-database-id-parameter-api-openapi.yml
  format: yaml
  label: The Open Movie Database ID Parameter API
  slug: the-open-movie-database-id-parameter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-id-parameter-api-openapi.yml
- filename: the-open-movie-database-movies-api-openapi.yml
  format: yaml
  label: The Open Movie Database Movies API
  slug: the-open-movie-database-movies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-open-movie-database/openapi/the-open-movie-database-movies-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You further agree not to access this Site by any means other than through the interface that we provide, unless otherwise specifically authorized by us in a separate written agreement.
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
    x-probed: https://www.omdbapi.com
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
name: The Open Movie Database
provenance_date: '2026-11-10'
provider_name: The Open Movie Database
provider_slug: the-open-movie-database
slug: the-open-movie-database-ai-preferences
source_date: '2026-11-10'
source_filename: the-open-movie-database-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.omdbapi.com/legal.htm
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: The Open Movie Database\naid: the-open-movie-database\nurl: https://www.omdbapi.com/legal.htm\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You further agree not to access this Site by any means other than through the interface that we provide,\n    unless otherwise specifically authorized by us in a separate written agreement.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.omdbapi.com\n"
source_yaml_url: https://artifacts.apis.io/the-open-movie-database/ai-preferences/the-open-movie-database-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from The Open Movie Database's own page on 2026-11-10.
synthetic: false
tags:
- Entertainment
- Movies
- Television
- IMDb
- Metadata
- Video
- Public APIs
- Ratings
- Posters
- Open Data
---
