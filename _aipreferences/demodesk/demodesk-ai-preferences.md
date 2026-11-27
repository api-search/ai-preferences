---
api_specs:
- filename: demodesk-externally-recorded-demos-api-openapi.yml
  format: yaml
  label: Demodesk Externally recorded demos API
  slug: demodesk-externally-recorded-demos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demodesk/openapi/demodesk-externally-recorded-demos-api-openapi.yml
- filename: demodesk-recordings-api-openapi.yml
  format: yaml
  label: Demodesk Recordings API
  slug: demodesk-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demodesk/openapi/demodesk-recordings-api-openapi.yml
- filename: demodesk-users-api-openapi.yml
  format: yaml
  label: Demodesk Users API
  slug: demodesk-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demodesk/openapi/demodesk-users-api-openapi.yml
- filename: demodesk-demodesk-public-api-api-openapi.yml
  format: yaml
  label: Demodesk Public API
  slug: demodesk-demodesk-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demodesk/openapi/demodesk-demodesk-public-api-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: the User may not use the SaaS in an automated, unattended, non-interactive server application or component
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: AI features are limited to 300k token evaluations per month.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://demodesk.ai/llms.txt
    x-probed: https://demodesk.com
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
name: Demodesk
provenance_date: '2026-11-09'
provider_name: Demodesk
provider_slug: demodesk
slug: demodesk-ai-preferences
source_date: '2026-11-09'
source_filename: demodesk-ai-preferences.yml
source_heading: AI Preferences
source_page: https://demodesk.ai/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Demodesk\naid: demodesk\nurl: https://demodesk.ai/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: AI features are limited to 300k token evaluations per month.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: the User may not use the SaaS in an automated, unattended, non-interactive server application or component\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n \
  \ ai_txt_url: null\n  llms_txt_url: https://demodesk.ai/llms.txt\n  x-probed: https://demodesk.com\n"
source_yaml_url: https://artifacts.apis.io/demodesk/ai-preferences/demodesk-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Demodesk's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Sales
- Artificial Intelligence
- Conversation Intelligence
- Video Conferencing
- CRM
- Transcription
- Webhook
- MCP
---
