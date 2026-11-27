---
api_specs:
- filename: amazon-iot-fleetwise-aws-iot-fleetwise-api-openapi.yml
  format: yaml
  label: Amazon IoT FleetWise AWS IoT FleetWise API
  slug: amazon-iot-fleetwise-aws-iot-fleetwise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-fleetwise/openapi/amazon-iot-fleetwise-aws-iot-fleetwise-api-openapi.yml
- filename: amazon-iot-fleetwise-operations-api-openapi.yml
  format: yaml
  label: Amazon IoT FleetWise Iot Fleetwise Operations API
  slug: amazon-iot-fleetwise-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-fleetwise/openapi/amazon-iot-fleetwise-operations-api-openapi.yml
- filename: amazon-iot-fleetwise-state-template-api-openapi.yml
  format: yaml
  label: Amazon IoT FleetWise Iot Fleetwise State Template API
  slug: amazon-iot-fleetwise-state-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-fleetwise/openapi/amazon-iot-fleetwise-state-template-api-openapi.yml
claim_count: 2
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
    stance: conditional
    text: such services may use cross-region inference, using the optimal AWS Region to process your Content when running model inference.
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
name: Amazon IoT FleetWise
provenance_date: '2026-11-09'
provider_name: Amazon IoT FleetWise
provider_slug: amazon-iot-fleetwise
slug: amazon-iot-fleetwise-ai-preferences
source_date: '2026-11-09'
source_filename: amazon-iot-fleetwise-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aws.amazon.com/service-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Amazon IoT FleetWise\naid: amazon-iot-fleetwise\nurl: https://aws.amazon.com/service-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: we may use and store your Amazon CloudWatch ML Content to develop and improve that functionality and its\n    underlying technologies\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: such services may use cross-region inference, using the optimal AWS Region to process your Content when\n    running model inference.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance:\
  \ unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aws.amazon.com\n"
source_yaml_url: https://artifacts.apis.io/amazon-iot-fleetwise/ai-preferences/amazon-iot-fleetwise-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Amazon IoT FleetWise's own page on 2026-11-09.
synthetic: false
tags:
- Automotive
- Amazon Web Services
- Connected Vehicles
- IoT
- Telematics
- Vehicle Data
---
