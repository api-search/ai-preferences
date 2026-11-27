---
api_specs:
- filename: tank-utility-authentication-api-openapi.yml
  format: yaml
  label: Tank Utility Authentication API
  slug: tank-utility-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tank-utility/openapi/tank-utility-authentication-api-openapi.yml
- filename: tank-utility-devices-api-openapi.yml
  format: yaml
  label: Tank Utility Devices API
  slug: tank-utility-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tank-utility/openapi/tank-utility-devices-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you agree not to access (or attempt to access) any of the Services by means other than through the interface that is provided by Tank Utility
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
    x-probed: https://tankutility.com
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
name: Tank Utility
provenance_date: '2026-11-10'
provider_name: Tank Utility
provider_slug: tank-utility
slug: tank-utility-ai-preferences
source_date: '2026-11-10'
source_filename: tank-utility-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tankutility.com/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tank Utility\naid: tank-utility\nurl: https://tankutility.com/tos/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you agree not to access (or attempt to access) any of the Services by means other than through the interface\n    that is provided by Tank Utility\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://tankutility.com\n"
source_yaml_url: https://artifacts.apis.io/tank-utility/ai-preferences/tank-utility-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Tank Utility's own page on 2026-11-10.
synthetic: false
tags:
- Propane
- Tank Monitoring
- IoT
- Fuel Delivery
- Telemetry
- Energy
- Sensors
- Company
---
