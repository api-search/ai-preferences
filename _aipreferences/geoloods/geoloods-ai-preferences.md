---
api_specs:
- filename: geoloods-agent-api-openapi.yml
  format: yaml
  label: Geoloods Agent API
  slug: geoloods-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoloods/openapi/geoloods-agent-api-openapi.yml
- filename: geoloods-bbox-api-openapi.yml
  format: yaml
  label: Geoloods Bbox API
  slug: geoloods-bbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoloods/openapi/geoloods-bbox-api-openapi.yml
- filename: geoloods-countries-api-openapi.yml
  format: yaml
  label: Geoloods Countries API
  slug: geoloods-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoloods/openapi/geoloods-countries-api-openapi.yml
- filename: geoloods-geocode-api-openapi.yml
  format: yaml
  label: Geoloods Geocode API
  slug: geoloods-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoloods/openapi/geoloods-geocode-api-openapi.yml
- filename: geoloods-nearby-api-openapi.yml
  format: yaml
  label: Geoloods Nearby API
  slug: geoloods-nearby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoloods/openapi/geoloods-nearby-api-openapi.yml
- filename: geoloods-search-api-openapi.yml
  format: yaml
  label: Geoloods Search API
  slug: geoloods-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoloods/openapi/geoloods-search-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, spider, or use automated means to access the Service excessively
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
    llms_txt_url: https://geoloods.io/llms.txt
    x-probed: https://geoloods.io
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
name: Geoloods
provenance_date: '2026-11-09'
provider_name: Geoloods
provider_slug: geoloods
slug: geoloods-ai-preferences
source_date: '2026-11-09'
source_filename: geoloods-ai-preferences.yml
source_heading: AI Preferences
source_page: https://geoloods.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Geoloods\naid: geoloods\nurl: https://geoloods.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, spider, or use automated means to access the Service excessively\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://geoloods.io/llms.txt\n  x-probed: https://geoloods.io\n"
source_yaml_url: https://artifacts.apis.io/geoloods/ai-preferences/geoloods-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Geoloods's own page on 2026-11-09.
synthetic: false
tags:
- Geocoding
- Place Search
- Location
- Coordinates
- Mapping
- Geospatial
- Agents
- OpenAPI
- Llms.txt
---
