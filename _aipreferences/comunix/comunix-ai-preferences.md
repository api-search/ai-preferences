---
api_specs:
- filename: comunix-comunix-api-api-openapi.yml
  format: yaml
  label: Comunix Comunix API
  slug: comunix-comunix-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunix/openapi/comunix-comunix-api-api-openapi.yml
- filename: comunix-incidents-api-openapi.yml
  format: yaml
  label: Comunix Incidents API
  slug: comunix-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunix/openapi/comunix-incidents-api-openapi.yml
- filename: comunix-register-api-openapi.yml
  format: yaml
  label: Comunix Register API
  slug: comunix-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunix/openapi/comunix-register-api-openapi.yml
- filename: comunix-sunshine-api-openapi.yml
  format: yaml
  label: Comunix Sunshine API
  slug: comunix-sunshine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunix/openapi/comunix-sunshine-api-openapi.yml
- filename: comunix-tickets-api-openapi.yml
  format: yaml
  label: Comunix Tickets API
  slug: comunix-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunix/openapi/comunix-tickets-api-openapi.yml
- filename: comunix-user-profiles-api-openapi.yml
  format: yaml
  label: Comunix User Profiles API
  slug: comunix-user-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunix/openapi/comunix-user-profiles-api-openapi.yml
- filename: comunix-users-api-openapi.yml
  format: yaml
  label: Comunix Users API
  slug: comunix-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comunix/openapi/comunix-users-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access or search or attempt to access or search the Services by any means (automated or otherwise);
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
    llms_txt_url: https://www.getcomunix.com/llms.txt
    x-probed: https://www.getcomunix.com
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
name: Comunix
provenance_date: '2026-11-09'
provider_name: Comunix
provider_slug: comunix
slug: comunix-ai-preferences
source_date: '2026-11-09'
source_filename: comunix-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getcomunix.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Comunix\naid: comunix\nurl: https://www.getcomunix.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access or search or attempt to access or search the Services by any means (automated or otherwise);\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.getcomunix.com/llms.txt\n\
  \  x-probed: https://www.getcomunix.com\n"
source_yaml_url: https://artifacts.apis.io/comunix/ai-preferences/comunix-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Comunix's own page on 2026-11-09.
synthetic: false
tags:
- Gaming
- Social
- Live
- Video Chat
- Poker
---
