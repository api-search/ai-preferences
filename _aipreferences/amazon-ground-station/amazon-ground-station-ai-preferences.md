---
api_specs:
- filename: amazon-ground-station-agent-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Agent API
  slug: amazon-ground-station-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-agent-api-openapi.yml
- filename: amazon-ground-station-config-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Config API
  slug: amazon-ground-station-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-config-api-openapi.yml
- filename: amazon-ground-station-contact-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Contact API
  slug: amazon-ground-station-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-contact-api-openapi.yml
- filename: amazon-ground-station-contacts-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Contacts API
  slug: amazon-ground-station-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-contacts-api-openapi.yml
- filename: amazon-ground-station-ephemerides-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Ephemerides API
  slug: amazon-ground-station-ephemerides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-ephemerides-api-openapi.yml
- filename: amazon-ground-station-ephemeris-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Ephemeris API
  slug: amazon-ground-station-ephemeris-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-ephemeris-api-openapi.yml
- filename: amazon-ground-station-groundstation-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Groundstation API
  slug: amazon-ground-station-groundstation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-groundstation-api-openapi.yml
- filename: amazon-ground-station-minute-usage-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Minute Usage API
  slug: amazon-ground-station-minute-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-minute-usage-api-openapi.yml
- filename: amazon-ground-station-missionprofile-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Missionprofile API
  slug: amazon-ground-station-missionprofile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-missionprofile-api-openapi.yml
- filename: amazon-ground-station-satellite-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Satellite API
  slug: amazon-ground-station-satellite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-satellite-api-openapi.yml
- filename: amazon-ground-station-tags-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Tags API
  slug: amazon-ground-station-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-tags-api-openapi.yml
- filename: amazon-ground-station-operations-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Ground Station Operations API
  slug: amazon-ground-station-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-operations-api-openapi.yml
- filename: amazon-ground-station-versions-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Ground Station Versions API
  slug: amazon-ground-station-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-versions-api-openapi.yml
- filename: amazon-ground-station-dataflow-endpoint-group-api-openapi.yml
  format: yaml
  label: Amazon Ground Station Dataflow Endpoint Group API
  slug: amazon-ground-station-dataflow-endpoint-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-ground-station/openapi/amazon-ground-station-dataflow-endpoint-group-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    x-probed: https://aws.amazon.com
  train_ai:
    stance: conditional
    text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its underlying technologies
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Amazon Ground Station
provenance_date: '2026-11-09'
provider_name: Amazon Ground Station
provider_slug: amazon-ground-station
slug: amazon-ground-station-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-ground-station-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon Ground Station\naid: amazon-ground-station\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-ground-station/ai-preferences/amazon-ground-station-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Amazon Ground Station's own page on 2026-11-09.
synthetic: false
tags:
- Amazon Web Services
- Data Processing
- IoT
- Satellite Communications
- Space Technology
- Satellite
---
