---
api_specs:
- filename: weatherapi-alerts-api-openapi.yml
  format: yaml
  label: WeatherAPI Alerts API
  slug: weatherapi-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherapi/openapi/weatherapi-alerts-api-openapi.yml
- filename: weatherapi-future-api-openapi.yml
  format: yaml
  label: WeatherAPI Future API
  slug: weatherapi-future-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherapi/openapi/weatherapi-future-api-openapi.yml
- filename: weatherapi-geo-api-openapi.yml
  format: yaml
  label: WeatherAPI Geo API
  slug: weatherapi-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherapi/openapi/weatherapi-geo-api-openapi.yml
- filename: weatherapi-history-api-openapi.yml
  format: yaml
  label: WeatherAPI History API
  slug: weatherapi-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherapi/openapi/weatherapi-history-api-openapi.yml
- filename: weatherapi-marine-api-openapi.yml
  format: yaml
  label: WeatherAPI Marine API
  slug: weatherapi-marine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherapi/openapi/weatherapi-marine-api-openapi.yml
- filename: weatherapi-sports-api-openapi.yml
  format: yaml
  label: WeatherAPI Sports API
  slug: weatherapi-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherapi/openapi/weatherapi-sports-api-openapi.yml
- filename: weatherapi-weather-api-openapi.yml
  format: yaml
  label: WeatherAPI Weather API
  slug: weatherapi-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherapi/openapi/weatherapi-weather-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scraping, bulk downloading, or systematic extraction of data beyond your subscribed plan limits.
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
    llms_txt_url: https://www.weatherapi.com/llms.txt
    x-probed: https://www.weatherapi.com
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
name: WeatherAPI
provenance_date: '2026-11-10'
provider_name: WeatherAPI
provider_slug: weatherapi
slug: weatherapi-ai-preferences
source_date: '2026-11-10'
source_filename: weatherapi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.weatherapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: WeatherAPI\naid: weatherapi\nurl: https://www.weatherapi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scraping, bulk downloading, or systematic extraction of data beyond your subscribed plan limits.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.weatherapi.com/llms.txt\n\
  \  x-probed: https://www.weatherapi.com\n"
source_yaml_url: https://artifacts.apis.io/weatherapi/ai-preferences/weatherapi-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from WeatherAPI's own page on 2026-11-10.
synthetic: false
tags:
- Weather
- Forecast
- History
- Marine
- Astronomy
- Geolocation
- Sports
- Alerts
- Public APIs
---
