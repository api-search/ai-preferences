---
api_specs:
- filename: swathapi-com-billing-api-openapi.yml
  format: yaml
  label: swathapi-com Billing API
  slug: swathapi-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-billing-api-openapi.yml
- filename: swathapi-com-monitors-api-openapi.yml
  format: yaml
  label: swathapi-com Monitors API
  slug: swathapi-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-monitors-api-openapi.yml
- filename: swathapi-com-property-api-openapi.yml
  format: yaml
  label: swathapi-com Property API
  slug: swathapi-com-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-property-api-openapi.yml
- filename: swathapi-com-signup-api-openapi.yml
  format: yaml
  label: swathapi-com Signup API
  slug: swathapi-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-signup-api-openapi.yml
- filename: swathapi-com-storms-api-openapi.yml
  format: yaml
  label: swathapi-com Storms API
  slug: swathapi-com-storms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-storms-api-openapi.yml
- filename: swathapi-com-swaths-api-openapi.yml
  format: yaml
  label: swathapi-com Swaths API
  slug: swathapi-com-swaths-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-swaths-api-openapi.yml
- filename: swathapi-com-usage-api-openapi.yml
  format: yaml
  label: swathapi-com Usage API
  slug: swathapi-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swathapi-com/openapi/swathapi-com-usage-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Circumventing metering, rotating accounts to avoid limits, scraping the public site in place of the API, or probing the Service for vulnerabilities is prohibited.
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
    x-probed: https://swathapi.com
  train_ai:
    stance: conditional
    text: You may not reverse engineer, decompile, or systematically extract the Service, its storm-detection outputs, or its datasets — including bulk-harvesting swath geometries, storm records, or map data from any endpoint or page to build, train, seed, or benchmark a competing product.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: swathapi-com
provenance_date: '2026-11-10'
provider_name: swathapi-com
provider_slug: swathapi-com
slug: swathapi-com-ai-preferences
source_date: '2026-11-10'
source_filename: swathapi-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://swathapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: swathapi-com\naid: swathapi-com\nurl: https://swathapi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You may not reverse engineer, decompile, or systematically extract the Service, its storm-detection outputs,\n    or its datasets — including bulk-harvesting swath geometries, storm records, or map data from any endpoint or\n    page to build, train, seed, or benchmark a competing product.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text:\
  \ Circumventing metering, rotating accounts to avoid limits, scraping the public site in place of the API,\n    or probing the Service for vulnerabilities is prohibited.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://swathapi.com\n"
source_yaml_url: https://artifacts.apis.io/swathapi-com/ai-preferences/swathapi-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from swathapi-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Weather
- Storm
- Artificial Intelligence
- NOAA
---
