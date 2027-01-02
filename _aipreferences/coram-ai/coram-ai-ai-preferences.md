---
api_specs:
- filename: coram-ai-alerts-api-openapi.yml
  format: yaml
  label: Coram Ai Alerts API
  slug: coram-ai-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-alerts-api-openapi.yml
- filename: coram-ai-camera-groups-api-openapi.yml
  format: yaml
  label: Coram Ai Camera Groups API
  slug: coram-ai-camera-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-camera-groups-api-openapi.yml
- filename: coram-ai-cameras-api-openapi.yml
  format: yaml
  label: Coram Ai Cameras API
  slug: coram-ai-cameras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-cameras-api-openapi.yml
- filename: coram-ai-doors-api-openapi.yml
  format: yaml
  label: Coram Ai Doors API
  slug: coram-ai-doors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-doors-api-openapi.yml
- filename: coram-ai-events-api-openapi.yml
  format: yaml
  label: Coram Ai Events API
  slug: coram-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-events-api-openapi.yml
- filename: coram-ai-locations-api-openapi.yml
  format: yaml
  label: Coram Ai Locations API
  slug: coram-ai-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-locations-api-openapi.yml
- filename: coram-ai-nvrs-api-openapi.yml
  format: yaml
  label: Coram Ai Nvrs API
  slug: coram-ai-nvrs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-nvrs-api-openapi.yml
- filename: coram-ai-reunification-api-openapi.yml
  format: yaml
  label: Coram Ai Reunification API
  slug: coram-ai-reunification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-reunification-api-openapi.yml
- filename: coram-ai-credentials-api-openapi.yml
  format: yaml
  label: Coram Ai Credentials API
  slug: coram-ai-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-credentials-api-openapi.yml
- filename: coram-ai-permissions-api-openapi.yml
  format: yaml
  label: Coram Ai Permissions API
  slug: coram-ai-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-permissions-api-openapi.yml
- filename: coram-ai-archives-api-openapi.yml
  format: yaml
  label: Coram Ai Archives API
  slug: coram-ai-archives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-archives-api-openapi.yml
- filename: coram-ai-downloads-api-openapi.yml
  format: yaml
  label: Coram Ai Downloads API
  slug: coram-ai-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-downloads-api-openapi.yml
- filename: coram-ai-face-profiles-api-openapi.yml
  format: yaml
  label: Coram Ai Face Profiles API
  slug: coram-ai-face-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-face-profiles-api-openapi.yml
- filename: coram-ai-webhooks-api-openapi.yml
  format: yaml
  label: Coram Ai Webhooks API
  slug: coram-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coram-ai/openapi/coram-ai-webhooks-api-openapi.yml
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
    llms_txt_url: https://www.coram.ai/llms.txt
    x-probed: https://coram.ai
  train_ai:
    stance: prohibited
    text: for the sole purposes of operating the Coram AI System and providing Customer use of the Coram AI System and Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Coram Ai
provenance_date: '2026-11-09'
provider_name: Coram AI
provider_slug: coram-ai
slug: coram-ai-ai-preferences
source_date: '2026-11-09'
source_filename: coram-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.coram.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Coram Ai\naid: coram-ai\nurl: https://www.coram.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: for the sole purposes of operating the Coram AI System and providing Customer use of the Coram AI System\n    and Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.coram.ai/llms.txt\n\
  \  x-probed: https://coram.ai\n"
source_yaml_url: https://artifacts.apis.io/coram-ai/ai-preferences/coram-ai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Coram Ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Physical Security
- Video Surveillance
- Access Control
- Artificial Intelligence
- Security Cameras
- Emergency Management
- Computer Vision
---
