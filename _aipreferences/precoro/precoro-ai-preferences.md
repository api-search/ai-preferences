---
api_specs:
- filename: precoro-openapi-generated.yml
  format: yaml
  label: Precoro API
  slug: precoro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/_ae-authored/precoro-openapi-generated.yml
- filename: precoro-invoices-api-openapi.yml
  format: yaml
  label: Precoro Invoices API
  slug: precoro-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-invoices-api-openapi.yml
- filename: precoro-items-api-openapi.yml
  format: yaml
  label: Precoro Items API
  slug: precoro-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-items-api-openapi.yml
- filename: precoro-legalentities-api-openapi.yml
  format: yaml
  label: Precoro Legalentities API
  slug: precoro-legalentities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-legalentities-api-openapi.yml
- filename: precoro-locations-api-openapi.yml
  format: yaml
  label: Precoro Locations API
  slug: precoro-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-locations-api-openapi.yml
- filename: precoro-purchaseorders-api-openapi.yml
  format: yaml
  label: Precoro Purchaseorders API
  slug: precoro-purchaseorders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-purchaseorders-api-openapi.yml
- filename: precoro-purchaserequisitions-api-openapi.yml
  format: yaml
  label: Precoro Purchaserequisitions API
  slug: precoro-purchaserequisitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-purchaserequisitions-api-openapi.yml
- filename: precoro-receipts-api-openapi.yml
  format: yaml
  label: Precoro Receipts API
  slug: precoro-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-receipts-api-openapi.yml
- filename: precoro-suppliers-api-openapi.yml
  format: yaml
  label: Precoro Suppliers API
  slug: precoro-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-suppliers-api-openapi.yml
- filename: precoro-taxes-api-openapi.yml
  format: yaml
  label: Precoro Taxes API
  slug: precoro-taxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precoro/openapi/precoro-taxes-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use data mining, bots, scraping tools, or similar data gathering or extraction methods
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: This Section governs the Customer's and its Users' use of the A.I. functions made available through the Precoro Account, including invoice matching and A.I. chat functionality.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://precoro.com/llms.txt
    x-probed: https://www.precoro.com
  train_ai:
    stance: prohibited
    text: Precoro will not use Customer Data to train or develop generalized A.I. or machine learning models, except as necessary to provide, maintain, secure, and support the Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Precoro
provenance_date: '2026-11-10'
provider_name: Precoro
provider_slug: precoro
slug: precoro-ai-preferences
source_date: '2026-11-10'
source_filename: precoro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://precoro.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Precoro\naid: precoro\nurl: https://precoro.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Precoro will not use Customer Data to train or develop generalized A.I. or machine learning models, except\n    as necessary to provide, maintain, secure, and support the Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: This Section governs the Customer's and its Users' use of the A.I. functions made available through the\n    Precoro Account, including invoice matching and A.I. chat functionality.\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use data mining, bots, scraping tools, or similar data gathering or extraction methods\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://precoro.com/llms.txt\n  x-probed: https://www.precoro.com\n"
source_yaml_url: https://artifacts.apis.io/precoro/ai-preferences/precoro-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Precoro's own page on 2026-11-10.
synthetic: false
tags:
- Procurement
- Spend Management
- Vendor Management
- Purchase-To-Pay
- AP Automation
- Contract Management
- AI Procurement
---
