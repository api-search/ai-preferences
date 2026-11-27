---
api_specs:
- filename: teambridge-collections-unified-api-api-openapi.yml
  format: yaml
  label: Teambridge Collections (Unified API) API
  slug: teambridge-collections-unified-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teambridge/openapi/teambridge-collections-unified-api-api-openapi.yml
- filename: teambridge-documents-api-openapi.yml
  format: yaml
  label: Teambridge Documents API
  slug: teambridge-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teambridge/openapi/teambridge-documents-api-openapi.yml
- filename: teambridge-mappings-api-openapi.yml
  format: yaml
  label: Teambridge Mappings API
  slug: teambridge-mappings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teambridge/openapi/teambridge-mappings-api-openapi.yml
- filename: teambridge-utilities-api-openapi.yml
  format: yaml
  label: Teambridge Utilities API
  slug: teambridge-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teambridge/openapi/teambridge-utilities-api-openapi.yml
- filename: teambridge-teambridge-external-api-api-openapi.yml
  format: yaml
  label: Teambridge External API
  slug: teambridge-teambridge-external-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teambridge/openapi/teambridge-teambridge-external-api-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Site for any purpose, including monitoring or copying any of the material on the Site.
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
    llms_txt_url: https://www.teambridge.com/llms.txt
    x-probed: https://teambridge.com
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
name: Teambridge
provenance_date: '2026-11-10'
provider_name: Teambridge
provider_slug: teambridge
slug: teambridge-ai-preferences
source_date: '2026-11-10'
source_filename: teambridge-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.teambridge.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Teambridge\naid: teambridge\nurl: https://www.teambridge.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access the Site for any purpose,\n    including monitoring or copying any of the material on the Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.teambridge.com/llms.txt\n  x-probed: https://teambridge.com\n"
source_yaml_url: https://artifacts.apis.io/teambridge/ai-preferences/teambridge-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Teambridge's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Workforce Management
- Scheduling
- Time Tracking
- Payroll
- Human Resources
- Frontline
- Webhook
---
