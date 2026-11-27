---
api_specs:
- filename: atvenu-atvenu-api-api-openapi.yml
  format: yaml
  label: atVenu AtVenu API
  slug: atvenu-atvenu-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-atvenu-api-api-openapi.yml
- filename: atvenu-download-api-openapi.yml
  format: yaml
  label: atVenu Download API
  slug: atvenu-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-download-api-openapi.yml
- filename: atvenu-downloads-api-openapi.yml
  format: yaml
  label: atVenu Downloads API
  slug: atvenu-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-downloads-api-openapi.yml
- filename: atvenu-help-center-api-openapi.yml
  format: yaml
  label: atVenu Help Center API
  slug: atvenu-help-center-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-help-center-api-openapi.yml
- filename: atvenu-incidents-api-openapi.yml
  format: yaml
  label: atVenu Incidents API
  slug: atvenu-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-incidents-api-openapi.yml
- filename: atvenu-incremental-api-openapi.yml
  format: yaml
  label: atVenu Incremental API
  slug: atvenu-incremental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-incremental-api-openapi.yml
- filename: atvenu-register-api-openapi.yml
  format: yaml
  label: atVenu Register API
  slug: atvenu-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-register-api-openapi.yml
- filename: atvenu-services-api-openapi.yml
  format: yaml
  label: atVenu Services API
  slug: atvenu-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-services-api-openapi.yml
- filename: atvenu-sunshine-api-openapi.yml
  format: yaml
  label: atVenu Sunshine API
  slug: atvenu-sunshine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-sunshine-api-openapi.yml
- filename: atvenu-tickets-api-openapi.yml
  format: yaml
  label: atVenu Tickets API
  slug: atvenu-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-tickets-api-openapi.yml
- filename: atvenu-user-profiles-api-openapi.yml
  format: yaml
  label: atVenu User Profiles API
  slug: atvenu-user-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-user-profiles-api-openapi.yml
- filename: atvenu-users-api-openapi.yml
  format: yaml
  label: atVenu Users API
  slug: atvenu-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-users-api-openapi.yml
- filename: atvenu-webhooks-api-openapi.yml
  format: yaml
  label: atVenu Webhooks API
  slug: atvenu-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-webhooks-api-openapi.yml
- filename: atvenu-webstore-api-openapi.yml
  format: yaml
  label: atVenu Webstore API
  slug: atvenu-webstore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-webstore-api-openapi.yml
- filename: atvenu-graph-ql-api-openapi.yml
  format: yaml
  label: atVenu Graph QL API
  slug: atvenu-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atvenu/openapi/atvenu-graph-ql-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by “bots” or other automated methods are not permitted.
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
    llms_txt_url: https://www.atvenu.com/llms.txt
    x-probed: https://www.atvenu.com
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
name: atVenu
provenance_date: '2026-11-09'
provider_name: atVenu
provider_slug: atvenu
slug: atvenu-ai-preferences
source_date: '2026-11-09'
source_filename: atvenu-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.atvenu.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: atVenu\naid: atvenu\nurl: https://www.atvenu.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by “bots” or other automated methods are not permitted.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.atvenu.com/llms.txt\n  x-probed: https://www.atvenu.com\n"
source_yaml_url: https://artifacts.apis.io/atvenu/ai-preferences/atvenu-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from atVenu's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Payments
- Live Events
- Commerce
- Point-of-Sale
---
