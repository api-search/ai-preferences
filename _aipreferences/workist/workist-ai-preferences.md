---
api_specs:
- filename: workist-delivery-notes-api-openapi.yml
  format: yaml
  label: Workist Delivery Notes API
  slug: workist-delivery-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-delivery-notes-api-openapi.yml
- filename: workist-invoices-api-openapi.yml
  format: yaml
  label: Workist Invoices API
  slug: workist-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-invoices-api-openapi.yml
- filename: workist-list-of-services-api-openapi.yml
  format: yaml
  label: Workist List Of Services API
  slug: workist-list-of-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-list-of-services-api-openapi.yml
- filename: workist-master-data-api-openapi.yml
  format: yaml
  label: Workist Master Data API
  slug: workist-master-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-master-data-api-openapi.yml
- filename: workist-order-confirmations-api-openapi.yml
  format: yaml
  label: Workist Order Confirmations API
  slug: workist-order-confirmations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-order-confirmations-api-openapi.yml
- filename: workist-orders-api-openapi.yml
  format: yaml
  label: Workist Orders API
  slug: workist-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-orders-api-openapi.yml
- filename: workist-property-bills-api-openapi.yml
  format: yaml
  label: Workist Property Bills API
  slug: workist-property-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-property-bills-api-openapi.yml
- filename: workist-rfq-api-openapi.yml
  format: yaml
  label: Workist Rfq API
  slug: workist-rfq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workist/openapi/workist-rfq-api-openapi.yml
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
    x-probed: https://www.workist.com
  train_ai:
    stance: conditional
    text: Customer-specific training of the AI Worker algorithm
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Workist
provenance_date: '2026-11-10'
provider_name: Workist
provider_slug: workist
slug: workist-ai-preferences
source_date: '2026-11-10'
source_filename: workist-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.workist.com/en/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Workist\naid: workist\nurl: https://www.workist.com/en/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer-specific training of the AI Worker algorithm\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.workist.com\n"
source_yaml_url: https://artifacts.apis.io/workist/ai-preferences/workist-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Workist's own page on 2026-11-10.
synthetic: false
tags:
- Documents
- Document Processing
- Artificial Intelligence
- Automation
- Order
- Invoices
- ERP
- B2B
- Master Data
---
