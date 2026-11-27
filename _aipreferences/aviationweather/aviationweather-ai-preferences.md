---
api_specs:
- filename: aviationweather-navigational-data-api-openapi.yml
  format: yaml
  label: Aviation Weather Center Navigational Data API
  slug: aviationweather-navigational-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationweather/openapi/aviationweather-navigational-data-api-openapi.yml
- filename: aviationweather-weather-data-api-openapi.yml
  format: yaml
  label: Aviation Weather Center Weather Data API
  slug: aviationweather-weather-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviationweather/openapi/aviationweather-weather-data-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Wait between consecutive requests — maximum 100 requests per minute. Exceeding request limits will result in access being blocked.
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
    x-probed: https://aviationweather.gov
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
name: Aviation Weather Center
provenance_date: '2026-11-09'
provider_name: Aviation Weather Center
provider_slug: aviationweather
slug: aviationweather-ai-preferences
source_date: '2026-11-09'
source_filename: aviationweather-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aviationweather.gov/data/api/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aviation Weather Center\naid: aviationweather\nurl: https://aviationweather.gov/data/api/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Wait between consecutive requests — maximum 100 requests per minute. Exceeding request limits will result\n    in access being blocked.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://aviationweather.gov\n"
source_yaml_url: https://artifacts.apis.io/aviationweather/ai-preferences/aviationweather-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Aviation Weather Center's own page on 2026-11-09.
synthetic: false
tags:
- Aviation
- Weather
- Government
- NOAA
- NWS
- METAR
- TAF
- PIREP
- SIGMET
- AIRMET
- Open Data
- Public APIs
---
