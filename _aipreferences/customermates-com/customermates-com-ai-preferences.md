---
api_specs:
- filename: customermates-com-addresses-api-openapi.yml
  format: yaml
  label: Customermates Addresses API
  slug: customermates-com-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-addresses-api-openapi.yml
- filename: customermates-com-data-views-api-openapi.yml
  format: yaml
  label: Customermates Data Views API
  slug: customermates-com-data-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-data-views-api-openapi.yml
- filename: customermates-com-files-api-openapi.yml
  format: yaml
  label: Customermates Files API
  slug: customermates-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-files-api-openapi.yml
- filename: customermates-com-knowledge-base-api-openapi.yml
  format: yaml
  label: Customermates Knowledge Base API
  slug: customermates-com-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-knowledge-base-api-openapi.yml
- filename: customermates-com-members-api-openapi.yml
  format: yaml
  label: Customermates Members API
  slug: customermates-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-members-api-openapi.yml
- filename: customermates-com-messaging-api-openapi.yml
  format: yaml
  label: Customermates Messaging API
  slug: customermates-com-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-messaging-api-openapi.yml
- filename: customermates-com-operations-api-openapi.yml
  format: yaml
  label: Customermates Operations API
  slug: customermates-com-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-operations-api-openapi.yml
- filename: customermates-com-record-links-api-openapi.yml
  format: yaml
  label: Customermates Record Links API
  slug: customermates-com-record-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-record-links-api-openapi.yml
- filename: customermates-com-records-api-openapi.yml
  format: yaml
  label: Customermates Records API
  slug: customermates-com-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-records-api-openapi.yml
- filename: customermates-com-roles-api-openapi.yml
  format: yaml
  label: Customermates Roles API
  slug: customermates-com-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-roles-api-openapi.yml
- filename: customermates-com-routines-api-openapi.yml
  format: yaml
  label: Customermates Routines API
  slug: customermates-com-routines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-routines-api-openapi.yml
- filename: customermates-com-trash-api-openapi.yml
  format: yaml
  label: Customermates Trash API
  slug: customermates-com-trash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-trash-api-openapi.yml
- filename: customermates-com-users-api-openapi.yml
  format: yaml
  label: Customermates Users API
  slug: customermates-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-users-api-openapi.yml
- filename: customermates-com-webhooks-api-openapi.yml
  format: yaml
  label: Customermates Webhooks API
  slug: customermates-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-webhooks-api-openapi.yml
- filename: customermates-com-widgets-api-openapi.yml
  format: yaml
  label: Customermates Widgets API
  slug: customermates-com-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customermates-com/openapi/customermates-com-widgets-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Where the software performs automated actions on connected accounts, the customer is responsible for appropriate human oversight and safeguards
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Mate routes model requests through Vercel AI Gateway to the selected downstream model provider identified in the current Subprocessors list
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://customermates.com/llms.txt
    x-probed: https://customermates.com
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
name: Customermates
provenance_date: '2026-11-09'
provider_name: Customermates
provider_slug: customermates-com
slug: customermates-com-ai-preferences
source_date: '2026-11-09'
source_filename: customermates-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://customermates.com/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Customermates\naid: customermates-com\nurl: https://customermates.com/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Mate routes model requests through Vercel AI Gateway to the selected downstream model provider identified\n    in the current Subprocessors list\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Where the software performs automated actions on connected accounts, the customer is responsible for appropriate\n    human oversight\
  \ and safeguards\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://customermates.com/llms.txt\n  x-probed: https://customermates.com\n"
source_yaml_url: https://artifacts.apis.io/customermates-com/ai-preferences/customermates-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Customermates's own page on 2026-11-09.
synthetic: false
tags:
- Company
- CRM
- Open Source
- Artificial Intelligence
- Software-as-a-Service
---
