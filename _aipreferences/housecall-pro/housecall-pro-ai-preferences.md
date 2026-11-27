---
api_specs:
- filename: housecall-pro-companies-api-openapi.yml
  format: yaml
  label: Housecall Pro Companies API
  slug: housecall-pro-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-companies-api-openapi.yml
- filename: housecall-pro-customers-api-openapi.yml
  format: yaml
  label: Housecall Pro Customers API
  slug: housecall-pro-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-customers-api-openapi.yml
- filename: housecall-pro-employees-api-openapi.yml
  format: yaml
  label: Housecall Pro Employees API
  slug: housecall-pro-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-employees-api-openapi.yml
- filename: housecall-pro-estimates-api-openapi.yml
  format: yaml
  label: Housecall Pro Estimates API
  slug: housecall-pro-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-estimates-api-openapi.yml
- filename: housecall-pro-invoices-api-openapi.yml
  format: yaml
  label: Housecall Pro Invoices API
  slug: housecall-pro-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-invoices-api-openapi.yml
- filename: housecall-pro-jobs-api-openapi.yml
  format: yaml
  label: Housecall Pro Jobs API
  slug: housecall-pro-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-jobs-api-openapi.yml
- filename: housecall-pro-leads-api-openapi.yml
  format: yaml
  label: Housecall Pro Leads API
  slug: housecall-pro-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-leads-api-openapi.yml
- filename: housecall-pro-line-items-api-openapi.yml
  format: yaml
  label: Housecall Pro Line Items API
  slug: housecall-pro-line-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-line-items-api-openapi.yml
- filename: housecall-pro-payments-api-openapi.yml
  format: yaml
  label: Housecall Pro Payments API
  slug: housecall-pro-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-payments-api-openapi.yml
- filename: housecall-pro-schedule-items-api-openapi.yml
  format: yaml
  label: Housecall Pro Schedule Items API
  slug: housecall-pro-schedule-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-schedule-items-api-openapi.yml
- filename: housecall-pro-webhooks-api-openapi.yml
  format: yaml
  label: Housecall Pro Webhooks API
  slug: housecall-pro-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/housecall-pro/openapi/housecall-pro-webhooks-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: By enabling or using HCP’s AI features and functionality (“AI Features”), you authorize Housecall Pro, where applicable within the functionality of the Services, to take automated or semi-automated actions based on Housecall Pro’s AI models
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Housecall Pro may use AI to transcribe and analyze your communications to us, and use AI-generated responses to your communications with Housecall Pro
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.housecallpro.com/llms.txt
    x-probed: https://www.housecallpro.com
  train_ai:
    stance: allowed
    text: By using our services, you acknowledge and consent to our collection, use, and processing of your information, content, and communications (“User Data”) for the improvement, development, and training of our artificial intelligence (AI) models and tools
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Housecall Pro
provenance_date: '2026-11-09'
provider_name: Housecall Pro
provider_slug: housecall-pro
slug: housecall-pro-ai-preferences
source_date: '2026-11-09'
source_filename: housecall-pro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.housecallpro.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Housecall Pro\naid: housecall-pro\nurl: https://www.housecallpro.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: By using our services, you acknowledge and consent to our collection, use, and processing of your information,\n    content, and communications (“User Data”) for the improvement, development, and training of our artificial intelligence\n    (AI) models and tools\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Housecall Pro may use AI to transcribe and analyze your communications to us, and use AI-generated responses\n\
  \    to your communications with Housecall Pro\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: By enabling or using HCP’s AI features and functionality (“AI Features”), you authorize Housecall Pro, where\n    applicable within the functionality of the Services, to take automated or semi-automated actions based on Housecall\n    Pro’s AI models\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.housecallpro.com/llms.txt\n  x-probed: https://www.housecallpro.com\n"
source_yaml_url: https://artifacts.apis.io/housecall-pro/ai-preferences/housecall-pro-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Housecall Pro's own page on 2026-11-09.
synthetic: false
tags:
- Home Services
- Field Service Management
- Scheduling
- Dispatching
- Invoicing
- Payments
- HVAC
- Plumbing
- Electrical
- Cleaning
- Landscaping
- Pest Control
- Software-as-a-Service
---
