---
api_specs:
- filename: hivemapper-account-api-openapi.yml
  format: yaml
  label: Hivemapper Account API
  slug: hivemapper-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemapper/openapi/hivemapper-account-api-openapi.yml
- filename: hivemapper-ai-events-api-openapi.yml
  format: yaml
  label: Hivemapper AI Events API
  slug: hivemapper-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemapper/openapi/hivemapper-ai-events-api-openapi.yml
- filename: hivemapper-bursts-api-openapi.yml
  format: yaml
  label: Hivemapper Bursts API
  slug: hivemapper-bursts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemapper/openapi/hivemapper-bursts-api-openapi.yml
- filename: hivemapper-imagery-api-openapi.yml
  format: yaml
  label: Hivemapper Imagery API
  slug: hivemapper-imagery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemapper/openapi/hivemapper-imagery-api-openapi.yml
- filename: hivemapper-map-features-api-openapi.yml
  format: yaml
  label: Hivemapper Map Features API
  slug: hivemapper-map-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemapper/openapi/hivemapper-map-features-api-openapi.yml
- filename: hivemapper-devices-api-openapi.yml
  format: yaml
  label: Hivemapper Devices API
  slug: hivemapper-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hivemapper/openapi/hivemapper-devices-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use automated tools, bots, or other means to extract data from the Network Displays in bulk.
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
    x-probed: https://hivemapper.com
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
name: Hivemapper
provenance_date: '2026-11-09'
provider_name: Hivemapper
provider_slug: hivemapper
slug: hivemapper-ai-preferences
source_date: '2026-11-09'
source_filename: hivemapper-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hivemapper.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hivemapper\naid: hivemapper\nurl: https://hivemapper.com/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use automated tools, bots, or other means to extract data from the Network Displays in bulk.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://hivemapper.com\n"
source_yaml_url: https://artifacts.apis.io/hivemapper/ai-preferences/hivemapper-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Hivemapper's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Logistics
- Mapping
- Geospatial
- Imagery
- Location
- Street View
- Mobility
- Machine Learning
- Web3
---
