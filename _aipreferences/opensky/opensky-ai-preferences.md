---
api_specs:
- filename: opensky-flights-api-openapi.yml
  format: yaml
  label: OpenSky Network Flights API
  slug: opensky-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensky/openapi/opensky-flights-api-openapi.yml
- filename: opensky-state-vectors-api-openapi.yml
  format: yaml
  label: OpenSky Network State Vectors API
  slug: opensky-state-vectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensky/openapi/opensky-state-vectors-api-openapi.yml
- filename: opensky-tracks-api-openapi.yml
  format: yaml
  label: OpenSky Network Tracks API
  slug: opensky-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensky/openapi/opensky-tracks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use of the REST API in any operational capacity — including but not limited to integration into a live product, service, or automated system — requires a written license from OpenSky Network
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
    x-probed: https://opensky-network.org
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
name: OpenSky Network
provenance_date: '2026-11-10'
provider_name: OpenSky Network
provider_slug: opensky
slug: opensky-ai-preferences
source_date: '2026-11-10'
source_filename: opensky-ai-preferences.yml
source_heading: AI Preferences
source_page: https://opensky-network.org/about/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: OpenSky Network\naid: opensky\nurl: https://opensky-network.org/about/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use of the REST API in any operational capacity — including but not limited to integration into a live product,\n    service, or automated system — requires a written license from OpenSky Network\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://opensky-network.org\n"
source_yaml_url: https://artifacts.apis.io/opensky/ai-preferences/opensky-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from OpenSky Network's own page on 2026-11-10.
synthetic: false
tags:
- Aviation
- Flight Tracking
- ADS-B
- Aircraft
- Airport
- Real-Time
- Historical Data
---
