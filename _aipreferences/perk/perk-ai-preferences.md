---
api_specs:
- filename: perk-cost-centers-api-openapi.yml
  format: yaml
  label: Perk Cost centers API
  slug: perk-cost-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perk/openapi/perk-cost-centers-api-openapi.yml
- filename: perk-custom-fields-api-openapi.yml
  format: yaml
  label: Perk Custom fields API
  slug: perk-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perk/openapi/perk-custom-fields-api-openapi.yml
- filename: perk-bookings-api-openapi.yml
  format: yaml
  label: Perk Bookings API
  slug: perk-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perk/openapi/perk-bookings-api-openapi.yml
- filename: perk-companies-api-openapi.yml
  format: yaml
  label: Perk Companies API
  slug: perk-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perk/openapi/perk-companies-api-openapi.yml
- filename: perk-invoices-api-openapi.yml
  format: yaml
  label: Perk Invoices API
  slug: perk-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perk/openapi/perk-invoices-api-openapi.yml
- filename: perk-profiles-api-openapi.yml
  format: yaml
  label: Perk Profiles API
  slug: perk-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perk/openapi/perk-profiles-api-openapi.yml
- filename: perk-schemas-api-openapi.yml
  format: yaml
  label: Perk Schemas API
  slug: perk-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perk/openapi/perk-schemas-api-openapi.yml
- filename: perk-suppliers-api-openapi.yml
  format: yaml
  label: Perk Suppliers API
  slug: perk-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perk/openapi/perk-suppliers-api-openapi.yml
- filename: perk-trips-api-openapi.yml
  format: yaml
  label: Perk Trips API
  slug: perk-trips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perk/openapi/perk-trips-api-openapi.yml
- filename: perk-users-api-openapi.yml
  format: yaml
  label: Perk Users API
  slug: perk-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perk/openapi/perk-users-api-openapi.yml
- filename: perk-webhooks-api-openapi.yml
  format: yaml
  label: Perk Webhooks API
  slug: perk-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perk/openapi/perk-webhooks-api-openapi.yml
- filename: perk-resource-types-api-openapi.yml
  format: yaml
  label: Perk Resource Types API
  slug: perk-resource-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perk/openapi/perk-resource-types-api-openapi.yml
- filename: perk-service-provider-config-api-openapi.yml
  format: yaml
  label: Perk Service Provider Config API
  slug: perk-service-provider-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/perk/openapi/perk-service-provider-config-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'You will not use an AI Client or the Perk MCP server to: (a) extract or collect data from the Perk Platform in bulk, or in any way designed to get around rate limits, scopes or access controls'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You choose your AI Client and its provider. Your use of it is governed by your own agreement with that provider.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.perk.com
  train_ai:
    stance: prohibited
    text: We do not use data exchanged through the Perk MCP server to train AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Perk
provenance_date: '2026-11-10'
provider_name: Perk
provider_slug: perk
slug: perk-ai-preferences
source_date: '2026-11-10'
source_filename: perk-ai-preferences.yml
source_heading: AI Preferences
source_page: https://developers.perk.com/docs/perk-marketplace-and-api-terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Perk\naid: perk\nurl: https://developers.perk.com/docs/perk-marketplace-and-api-terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use data exchanged through the Perk MCP server to train AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You choose your AI Client and its provider. Your use of it is governed by your own agreement with that provider.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'You will not use an AI Client or the Perk MCP server to: (a) extract or\
  \ collect data from the Perk Platform\n    in bulk, or in any way designed to get around rate limits, scopes or access controls'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.perk.com\n"
source_yaml_url: https://artifacts.apis.io/perk/ai-preferences/perk-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Perk's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Corporate Travel
- Expense Management
- Spend Management
- Travel
- Invoices
- Fintech
- Software-as-a-Service
- Business Travel
- Travel Management
- Expenses
- Booking
---
