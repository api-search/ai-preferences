---
api_specs:
- filename: flightaware-airports-api-openapi.yml
  format: yaml
  label: FlightAware Airports API
  slug: flightaware-airports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-airports-api-openapi.yml
- filename: flightaware-alerts-api-openapi.yml
  format: yaml
  label: FlightAware Alerts API
  slug: flightaware-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-alerts-api-openapi.yml
- filename: flightaware-flights-api-openapi.yml
  format: yaml
  label: FlightAware Flights API
  slug: flightaware-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-flights-api-openapi.yml
- filename: flightaware-foresight-api-openapi.yml
  format: yaml
  label: FlightAware Foresight API
  slug: flightaware-foresight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-foresight-api-openapi.yml
- filename: flightaware-history-api-openapi.yml
  format: yaml
  label: FlightAware History API
  slug: flightaware-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-history-api-openapi.yml
- filename: flightaware-miscellaneous-api-openapi.yml
  format: yaml
  label: FlightAware Miscellaneous API
  slug: flightaware-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-miscellaneous-api-openapi.yml
- filename: flightaware-operators-api-openapi.yml
  format: yaml
  label: FlightAware Operators API
  slug: flightaware-operators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-operators-api-openapi.yml
- filename: flightaware-account-api-openapi.yml
  format: yaml
  label: FlightAware Account API
  slug: flightaware-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flightaware/openapi/flightaware-account-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you may only access the Website with a human-operated interactive web browser and not with any program, collection agent, or "robot" for any purpose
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
    x-probed: https://www.flightaware.com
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
name: FlightAware
provenance_date: '2026-11-09'
provider_name: FlightAware
provider_slug: flightaware
slug: flightaware-ai-preferences
source_date: '2026-11-09'
source_filename: flightaware-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.flightaware.com/about/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FlightAware\naid: flightaware\nurl: https://www.flightaware.com/about/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you may only access the Website with a human-operated interactive web browser and not with any program,\n    collection agent, or \"robot\" for any purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.flightaware.com\n"
source_yaml_url: https://artifacts.apis.io/flightaware/ai-preferences/flightaware-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from FlightAware's own page on 2026-11-09.
synthetic: false
tags:
- Aviation
- Flights
- Flight Tracking
- Mapping
- Radar
- Satellite
- Traffic Control
---
