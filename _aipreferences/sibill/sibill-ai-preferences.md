---
api_specs:
- filename: sibill-account-api-openapi.yml
  format: yaml
  label: Sibill Account API
  slug: sibill-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-account-api-openapi.yml
- filename: sibill-category-api-openapi.yml
  format: yaml
  label: Sibill Category API
  slug: sibill-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-category-api-openapi.yml
- filename: sibill-company-api-openapi.yml
  format: yaml
  label: Sibill Company API
  slug: sibill-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-company-api-openapi.yml
- filename: sibill-counterpart-api-openapi.yml
  format: yaml
  label: Sibill Counterpart API
  slug: sibill-counterpart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-counterpart-api-openapi.yml
- filename: sibill-document-api-openapi.yml
  format: yaml
  label: Sibill Document API
  slug: sibill-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-document-api-openapi.yml
- filename: sibill-documentsectional-api-openapi.yml
  format: yaml
  label: Sibill DocumentSectional API
  slug: sibill-documentsectional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-documentsectional-api-openapi.yml
- filename: sibill-flow-api-openapi.yml
  format: yaml
  label: Sibill Flow API
  slug: sibill-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-flow-api-openapi.yml
- filename: sibill-payment-api-openapi.yml
  format: yaml
  label: Sibill Payment API
  slug: sibill-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-payment-api-openapi.yml
- filename: sibill-product-api-openapi.yml
  format: yaml
  label: Sibill Product API
  slug: sibill-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-product-api-openapi.yml
- filename: sibill-reconciliation-api-openapi.yml
  format: yaml
  label: Sibill Reconciliation API
  slug: sibill-reconciliation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-reconciliation-api-openapi.yml
- filename: sibill-subcategory-api-openapi.yml
  format: yaml
  label: Sibill Subcategory API
  slug: sibill-subcategory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-subcategory-api-openapi.yml
- filename: sibill-transaction-api-openapi.yml
  format: yaml
  label: Sibill Transaction API
  slug: sibill-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sibill/openapi/sibill-transaction-api-openapi.yml
claim_count: 2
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
    stance: allowed
    text: Nell’erogazione dei Servizi, Sibill integra nella Piattaforma strumenti di intelligenza artificiale
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://sibill.com
  train_ai:
    stance: prohibited
    text: non vengano trattenuti dai provider né utilizzati per addestrare i loro modelli
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sibill
provenance_date: '2026-11-10'
provider_name: Sibill
provider_slug: sibill
slug: sibill-ai-preferences
source_date: '2026-11-10'
source_filename: sibill-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sibill.com/termini-e-condizioni/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sibill\naid: sibill\nurl: https://sibill.com/termini-e-condizioni/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: non vengano trattenuti dai provider né utilizzati per addestrare i loro modelli\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Nell’erogazione dei Servizi, Sibill integra nella Piattaforma strumenti di intelligenza artificiale\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sibill.com\n"
source_yaml_url: https://artifacts.apis.io/sibill/ai-preferences/sibill-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Sibill's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Invoicing
- Payments
- Reconciliation
- Accounting
- Banking
- Small Business
- Open Banking
- E-Invoicing
- Italy
---
