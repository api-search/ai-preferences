---
api_specs:
- filename: absentify-absences-api-openapi.yml
  format: yaml
  label: Absentify Absences API
  slug: absentify-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-absences-api-openapi.yml
- filename: absentify-departments-api-openapi.yml
  format: yaml
  label: Absentify Departments API
  slug: absentify-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-departments-api-openapi.yml
- filename: absentify-leave-types-api-openapi.yml
  format: yaml
  label: Absentify Leave types API
  slug: absentify-leave-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-leave-types-api-openapi.yml
- filename: absentify-members-api-openapi.yml
  format: yaml
  label: Absentify Members API
  slug: absentify-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-members-api-openapi.yml
- filename: absentify-public-holidays-api-openapi.yml
  format: yaml
  label: Absentify Public holidays API
  slug: absentify-public-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-public-holidays-api-openapi.yml
- filename: absentify-requests-api-openapi.yml
  format: yaml
  label: Absentify Requests API
  slug: absentify-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-requests-api-openapi.yml
- filename: absentify-workspace-api-openapi.yml
  format: yaml
  label: Absentify Workspace API
  slug: absentify-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-workspace-api-openapi.yml
- filename: absentify-allowance-management-api-openapi.yml
  format: yaml
  label: Absentify Allowance Management API
  slug: absentify-allowance-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-allowance-management-api-openapi.yml
- filename: absentify-exports-api-openapi.yml
  format: yaml
  label: Absentify Exports API
  slug: absentify-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-exports-api-openapi.yml
- filename: absentify-out-of-office-api-openapi.yml
  format: yaml
  label: Absentify Out of office API
  slug: absentify-out-of-office-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-out-of-office-api-openapi.yml
- filename: absentify-overtime-api-openapi.yml
  format: yaml
  label: Absentify Overtime API
  slug: absentify-overtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/absentify/openapi/absentify-overtime-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated systems, bots, or scripts to access the Service without authorization.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: When this access is enabled, the product assistant may retrieve relevant workspace data within the user's application permissions and transmit it to Microsoft Azure AI services to answer questions or assist with expressly requested actions.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://absentify.com/llms.txt
    x-probed: https://www.absentify.com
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
name: Absentify
provenance_date: '2026-11-09'
provider_name: Absentify
provider_slug: absentify
slug: absentify-ai-preferences
source_date: '2026-11-09'
source_filename: absentify-ai-preferences.yml
source_heading: AI Preferences
source_page: https://absentify.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Absentify\naid: absentify\nurl: https://absentify.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: When this access is enabled, the product assistant may retrieve relevant workspace data within the user's\n    application permissions and transmit it to Microsoft Azure AI services to answer questions or assist with expressly\n    requested actions.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated systems, bots,\
  \ or scripts to access the Service without authorization.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://absentify.com/llms.txt\n  x-probed: https://www.absentify.com\n"
source_yaml_url: https://artifacts.apis.io/absentify/ai-preferences/absentify-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Absentify's own page on 2026-11-09.
synthetic: false
tags:
- Absence Management
- Human Resources
- Leave Management
- Microsoft Teams
---
