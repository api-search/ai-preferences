---
api_specs:
- filename: dispatch-appointments-api-openapi.yml
  format: yaml
  label: Dispatch Appointments API
  slug: dispatch-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-appointments-api-openapi.yml
- filename: dispatch-authentication-api-openapi.yml
  format: yaml
  label: Dispatch Authentication API
  slug: dispatch-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-authentication-api-openapi.yml
- filename: dispatch-brands-api-openapi.yml
  format: yaml
  label: Dispatch Brands API
  slug: dispatch-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-brands-api-openapi.yml
- filename: dispatch-customers-api-openapi.yml
  format: yaml
  label: Dispatch Customers API
  slug: dispatch-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-customers-api-openapi.yml
- filename: dispatch-files-api-openapi.yml
  format: yaml
  label: Dispatch Files API
  slug: dispatch-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-files-api-openapi.yml
- filename: dispatch-jobs-api-openapi.yml
  format: yaml
  label: Dispatch Jobs API
  slug: dispatch-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-jobs-api-openapi.yml
- filename: dispatch-organizations-api-openapi.yml
  format: yaml
  label: Dispatch Organizations API
  slug: dispatch-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-organizations-api-openapi.yml
- filename: dispatch-sources-api-openapi.yml
  format: yaml
  label: Dispatch Sources API
  slug: dispatch-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-sources-api-openapi.yml
- filename: dispatch-survey-responses-api-openapi.yml
  format: yaml
  label: Dispatch Survey Responses API
  slug: dispatch-survey-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-survey-responses-api-openapi.yml
- filename: dispatch-users-api-openapi.yml
  format: yaml
  label: Dispatch Users API
  slug: dispatch-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-users-api-openapi.yml
- filename: dispatch-work-orders-api-openapi.yml
  format: yaml
  label: Dispatch Work Orders API
  slug: dispatch-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dispatch/openapi/dispatch-work-orders-api-openapi.yml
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
    llms_txt_url: null
    x-probed: https://dispatch.me
  train_ai:
    stance: prohibited
    text: 'You will not, and will not allow third parties under your direction to: (i) use Third Party Content or Third Party Applications to create, train, or improve (directly or indirectly) a similar product or service, including any machine translation engine'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Dispatch
provenance_date: '2026-11-09'
provider_name: Dispatch
provider_slug: dispatch
slug: dispatch-ai-preferences
source_date: '2026-11-09'
source_filename: dispatch-ai-preferences.yml
source_heading: AI Preferences
source_page: https://dispatch.me/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dispatch\naid: dispatch\nurl: https://dispatch.me/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 'You will not, and will not allow third parties under your direction to: (i) use Third Party Content or\n    Third Party Applications to create, train, or improve (directly or indirectly) a similar product or service,\n    including any machine translation engine'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://dispatch.me\n"
source_yaml_url: https://artifacts.apis.io/dispatch/ai-preferences/dispatch-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Dispatch's own page on 2026-11-09.
synthetic: false
tags:
- Field Service Management
- Service Orchestration
- Work Orders
- Scheduling
- Contractor Networks
- Home Services
- Warranty
- Customer Experience
- Logistics
- Company
---
