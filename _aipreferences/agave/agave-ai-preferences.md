---
api_specs:
- filename: agave-budgets-api-openapi.yml
  format: yaml
  label: Agave Budgets API
  slug: agave-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-budgets-api-openapi.yml
- filename: agave-contracts-api-openapi.yml
  format: yaml
  label: Agave Contracts API
  slug: agave-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-contracts-api-openapi.yml
- filename: agave-cost-codes-api-openapi.yml
  format: yaml
  label: Agave Cost Codes API
  slug: agave-cost-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-cost-codes-api-openapi.yml
- filename: agave-employees-api-openapi.yml
  format: yaml
  label: Agave Employees API
  slug: agave-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-employees-api-openapi.yml
- filename: agave-invoices-api-openapi.yml
  format: yaml
  label: Agave Invoices API
  slug: agave-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-invoices-api-openapi.yml
- filename: agave-link-sessions-api-openapi.yml
  format: yaml
  label: Agave Link Sessions API
  slug: agave-link-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-link-sessions-api-openapi.yml
- filename: agave-projects-api-openapi.yml
  format: yaml
  label: Agave Projects API
  slug: agave-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-projects-api-openapi.yml
- filename: agave-timesheets-api-openapi.yml
  format: yaml
  label: Agave Timesheets API
  slug: agave-timesheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-timesheets-api-openapi.yml
- filename: agave-vendors-api-openapi.yml
  format: yaml
  label: Agave Vendors API
  slug: agave-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-vendors-api-openapi.yml
- filename: agave-common-api-openapi.yml
  format: yaml
  label: Agave Common API
  slug: agave-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-common-api-openapi.yml
- filename: agave-customer-management-api-openapi.yml
  format: yaml
  label: Agave Customer Management API
  slug: agave-customer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-customer-management-api-openapi.yml
- filename: agave-file-management-api-openapi.yml
  format: yaml
  label: Agave File Management API
  slug: agave-file-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-file-management-api-openapi.yml
- filename: agave-financials-management-api-openapi.yml
  format: yaml
  label: Agave Financials Management API
  slug: agave-financials-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-financials-management-api-openapi.yml
- filename: agave-project-management-api-openapi.yml
  format: yaml
  label: Agave Project Management API
  slug: agave-project-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-project-management-api-openapi.yml
- filename: agave-service-management-api-openapi.yml
  format: yaml
  label: Agave Service Management API
  slug: agave-service-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-service-management-api-openapi.yml
- filename: agave-webhooks-api-openapi.yml
  format: yaml
  label: Agave Webhooks API
  slug: agave-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agave/openapi/agave-webhooks-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Site.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://useagave.com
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
name: Agave
provenance_date: '2026-11-09'
provider_name: Agave
provider_slug: agave
slug: agave-ai-preferences
source_date: '2026-11-09'
source_filename: agave-ai-preferences.yml
source_heading: AI Preferences
source_page: https://useagave.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agave\naid: agave\nurl: https://useagave.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using\n    any data mining, robots, or similar data gathering and extraction tools.\nagent_purchases:\n  stance: prohibited\n  text: Use\
  \ a buying agent or purchasing agent to make purchases on the Site.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://useagave.com\n"
source_yaml_url: https://artifacts.apis.io/agave/ai-preferences/agave-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Agave's own page on 2026-11-09.
synthetic: false
tags:
- Accounting
- Construction
- Integration
- ERP
- Project Management
- Unified API
- iPaaS
- Webhook
- Field Service Management
- Invoicing
---
