---
api_specs:
- filename: balena-applications-api-openapi.yml
  format: yaml
  label: Balena Applications API
  slug: balena-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balena/openapi/balena-applications-api-openapi.yml
- filename: balena-device-tags-api-openapi.yml
  format: yaml
  label: Balena Device Tags API
  slug: balena-device-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balena/openapi/balena-device-tags-api-openapi.yml
- filename: balena-devices-api-openapi.yml
  format: yaml
  label: Balena Devices API
  slug: balena-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balena/openapi/balena-devices-api-openapi.yml
- filename: balena-releases-api-openapi.yml
  format: yaml
  label: Balena Releases API
  slug: balena-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balena/openapi/balena-releases-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: We don’t allow for bots or other automation tools to register Accounts, and registering an Account this way is prohibited.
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
    x-probed: https://www.balena.io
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
name: Balena
provenance_date: '2026-11-09'
provider_name: Balena
provider_slug: balena
slug: balena-ai-preferences
source_date: '2026-11-09'
source_filename: balena-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.balena.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Balena\naid: balena\nurl: https://www.balena.io/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: We don’t allow for bots or other automation tools to register Accounts, and registering an Account this\n    way is prohibited.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n \
  \ x-probed: https://www.balena.io\n"
source_yaml_url: https://artifacts.apis.io/balena/ai-preferences/balena-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from Balena's own page on 2026-11-09.
synthetic: false
tags:
- Containers
- Device Management
- Edge
- Embedded Linux
- Fleet Management
- IoT
- OTA
- Provisioning
- Releases
---
