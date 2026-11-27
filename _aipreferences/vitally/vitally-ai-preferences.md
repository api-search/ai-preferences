---
api_specs:
- filename: vitally-accounts-api-openapi.yml
  format: yaml
  label: Vitally Accounts API
  slug: vitally-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-accounts-api-openapi.yml
- filename: vitally-admins-api-openapi.yml
  format: yaml
  label: Vitally Admins API
  slug: vitally-admins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-admins-api-openapi.yml
- filename: vitally-conversations-api-openapi.yml
  format: yaml
  label: Vitally Conversations API
  slug: vitally-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-conversations-api-openapi.yml
- filename: vitally-custom-objects-api-openapi.yml
  format: yaml
  label: Vitally Custom Objects API
  slug: vitally-custom-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-custom-objects-api-openapi.yml
- filename: vitally-notes-api-openapi.yml
  format: yaml
  label: Vitally Notes API
  slug: vitally-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-notes-api-openapi.yml
- filename: vitally-nps-responses-api-openapi.yml
  format: yaml
  label: Vitally NPS Responses API
  slug: vitally-nps-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-nps-responses-api-openapi.yml
- filename: vitally-organizations-api-openapi.yml
  format: yaml
  label: Vitally Organizations API
  slug: vitally-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-organizations-api-openapi.yml
- filename: vitally-tasks-api-openapi.yml
  format: yaml
  label: Vitally Tasks API
  slug: vitally-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-tasks-api-openapi.yml
- filename: vitally-users-api-openapi.yml
  format: yaml
  label: Vitally Users API
  slug: vitally-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vitally/openapi/vitally-users-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Attempt to access or search the Services or download content from the Services using any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other than the software and/or search agents provided by Vitally or other generally available third-party web browsers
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
    x-probed: https://vitally.io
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
name: Vitally
provenance_date: '2026-11-10'
provider_name: Vitally
provider_slug: vitally
slug: vitally-ai-preferences
source_date: '2026-11-10'
source_filename: vitally-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.vitally.io/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vitally\naid: vitally\nurl: https://www.vitally.io/terms-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Attempt to access or search the Services or download content from the Services using any engine, software,\n    tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other\n    than the software and/or search agents provided by Vitally\
  \ or other generally available third-party web browsers\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://vitally.io\n"
source_yaml_url: https://artifacts.apis.io/vitally/ai-preferences/vitally-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Vitally's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Customer Success
- Software-as-a-Service
- CRM
- NPS
- Surveys
- Analytics
- Artificial Intelligence
---
