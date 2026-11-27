---
api_specs:
- filename: door-access-management-api-openapi.yml
  format: yaml
  label: Door Access Management API
  slug: door-access-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/door/openapi/door-access-management-api-openapi.yml
- filename: door-buildings-api-openapi.yml
  format: yaml
  label: Door Buildings API
  slug: door-buildings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/door/openapi/door-buildings-api-openapi.yml
- filename: door-doors-and-keys-api-openapi.yml
  format: yaml
  label: Door Doors and Keys API
  slug: door-doors-and-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/door/openapi/door-doors-and-keys-api-openapi.yml
- filename: door-partner-authentication-api-openapi.yml
  format: yaml
  label: Door Partner Authentication API
  slug: door-partner-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/door/openapi/door-partner-authentication-api-openapi.yml
- filename: door-user-authentication-api-openapi.yml
  format: yaml
  label: Door User Authentication API
  slug: door-user-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/door/openapi/door-user-authentication-api-openapi.yml
- filename: door-users-api-openapi.yml
  format: yaml
  label: Door Users API
  slug: door-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/door/openapi/door-users-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Services for any purpose, including monitoring or copying any of the material on the Services.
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
    x-probed: https://door.com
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
name: Door
provenance_date: '2026-11-09'
provider_name: Door
provider_slug: door
slug: door-ai-preferences
source_date: '2026-11-09'
source_filename: door-ai-preferences.yml
source_heading: AI Preferences
source_page: https://door.com/policy/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Door\naid: door\nurl: https://door.com/policy/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access the Services for any purpose,\n    including monitoring or copying any of the material on the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://door.com\n"
source_yaml_url: https://artifacts.apis.io/door/ai-preferences/door-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Door's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Access Control
- Smart Buildings
- PropTech
- Physical Security
- IoT
- Multifamily
- Real Estate
- Smart Lock
- Building Automation
---
