---
api_specs:
- filename: car-api-account-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Account API
  slug: car-api-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-account-api-openapi.yml
- filename: car-api-auth-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Auth API
  slug: car-api-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-auth-api-openapi.yml
- filename: car-api-bodies-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Bodies API
  slug: car-api-bodies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-bodies-api-openapi.yml
- filename: car-api-colors-exterior-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Colors (Exterior) API
  slug: car-api-colors-exterior-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-colors-exterior-api-openapi.yml
- filename: car-api-colors-interior-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Colors (Interior) API
  slug: car-api-colors-interior-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-colors-interior-api-openapi.yml
- filename: car-api-data-feeds-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Data Feeds API
  slug: car-api-data-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-data-feeds-api-openapi.yml
- filename: car-api-engines-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Engines API
  slug: car-api-engines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-engines-api-openapi.yml
- filename: car-api-makes-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Makes API
  slug: car-api-makes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-makes-api-openapi.yml
- filename: car-api-mileages-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Mileages API
  slug: car-api-mileages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-mileages-api-openapi.yml
- filename: car-api-models-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Models API
  slug: car-api-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-models-api-openapi.yml
- filename: car-api-trims-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Trims API
  slug: car-api-trims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-trims-api-openapi.yml
- filename: car-api-vehicle-attributes-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Vehicle Attributes API
  slug: car-api-vehicle-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-vehicle-attributes-api-openapi.yml
- filename: car-api-vin-decoder-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Vin Decoder API
  slug: car-api-vin-decoder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-vin-decoder-api-openapi.yml
- filename: car-api-years-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Years API
  slug: car-api-years-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-years-api-openapi.yml
- filename: car-api-license-plate-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) License Plate API
  slug: car-api-license-plate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-license-plate-api-openapi.yml
- filename: car-api-obd-codes-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) OBD Codes API
  slug: car-api-obd-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-obd-codes-api-openapi.yml
- filename: car-api-sub-models-api-openapi.yml
  format: yaml
  label: Car API (carapi.app) Sub Models API
  slug: car-api-sub-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/car-api/openapi/car-api-sub-models-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: access or use the Services by means of scraping, harvesting, or other automated means not expressly authorized under your subscription plan;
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
    x-probed: https://carapi.app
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
name: Car API (carapi.app)
provenance_date: '2026-11-09'
provider_name: Car API (carapi.app)
provider_slug: car-api
slug: car-api-ai-preferences
source_date: '2026-11-09'
source_filename: car-api-ai-preferences.yml
source_heading: AI Preferences
source_page: https://carapi.app/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Car API (carapi.app)\naid: car-api\nurl: https://carapi.app/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: access or use the Services by means of scraping, harvesting, or other automated means not expressly authorized\n    under your subscription plan;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://carapi.app\n"
source_yaml_url: https://artifacts.apis.io/car-api/ai-preferences/car-api-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Car API (carapi.app)'s own page on 2026-11-09.
synthetic: false
tags:
- Automobiles
- Automotive Data
- Cars
- License Plate Decoder
- OBD-II
- Power-Sports
- Vehicle API
- Vehicle Specifications
- Vehicles
- VIN Decoding
---
