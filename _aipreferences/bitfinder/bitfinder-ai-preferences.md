---
api_specs:
- filename: bitfinder-air-data-api-openapi.yml
  format: yaml
  label: Bitfinder Air Data API
  slug: bitfinder-air-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitfinder/openapi/bitfinder-air-data-api-openapi.yml
- filename: bitfinder-devices-api-openapi.yml
  format: yaml
  label: Bitfinder Devices API
  slug: bitfinder-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitfinder/openapi/bitfinder-devices-api-openapi.yml
- filename: bitfinder-user-api-openapi.yml
  format: yaml
  label: Bitfinder User API
  slug: bitfinder-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitfinder/openapi/bitfinder-user-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you agree not to access (or attempt to access) any of the Services by means other than through the interface that is provided by Bitfinder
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
    x-probed: https://getawair.com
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
name: Bitfinder
provenance_date: '2026-11-09'
provider_name: Bitfinder
provider_slug: bitfinder
slug: bitfinder-ai-preferences
source_date: '2026-11-09'
source_filename: bitfinder-ai-preferences.yml
source_heading: AI Preferences
source_page: https://getawair.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bitfinder\naid: bitfinder\nurl: https://getawair.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you agree not to access (or attempt to access) any of the Services by means other than through the interface\n    that is provided by Bitfinder\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://getawair.com\n"
source_yaml_url: https://artifacts.apis.io/bitfinder/ai-preferences/bitfinder-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Bitfinder's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Air Quality
- IoT
- Environmental Monitoring
- Smart Home
- Sensors
- Health
- Developer API
---
