---
api_specs:
- filename: propertyme-connection-api-openapi.yml
  format: yaml
  label: PropertyMe Connection API
  slug: propertyme-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyme/openapi/propertyme-connection-api-openapi.yml
- filename: propertyme-scope-activities-api-openapi.yml
  format: yaml
  label: 'PropertyMe Scope: Activities API'
  slug: propertyme-scope-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyme/openapi/propertyme-scope-activities-api-openapi.yml
- filename: propertyme-scope-bills-api-openapi.yml
  format: yaml
  label: 'PropertyMe Scope: Bills API'
  slug: propertyme-scope-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyme/openapi/propertyme-scope-bills-api-openapi.yml
- filename: propertyme-scope-contacts-api-openapi.yml
  format: yaml
  label: 'PropertyMe Scope: Contacts API'
  slug: propertyme-scope-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyme/openapi/propertyme-scope-contacts-api-openapi.yml
- filename: propertyme-scope-messages-api-openapi.yml
  format: yaml
  label: 'PropertyMe Scope: Messages API'
  slug: propertyme-scope-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyme/openapi/propertyme-scope-messages-api-openapi.yml
- filename: propertyme-scope-properties-api-openapi.yml
  format: yaml
  label: 'PropertyMe Scope: Properties API'
  slug: propertyme-scope-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyme/openapi/propertyme-scope-properties-api-openapi.yml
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
    x-probed: https://www.propertyme.com.au
  train_ai:
    stance: allowed
    text: 'for the purpose of: providing, modifying or improving the Services, including to train, develop and improve models and algorithms used in connection with our Services'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: PropertyMe
provenance_date: '2026-11-10'
provider_name: PropertyMe
provider_slug: propertyme
slug: propertyme-ai-preferences
source_date: '2026-11-10'
source_filename: propertyme-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.propertyme.com.au/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PropertyMe\naid: propertyme\nurl: https://www.propertyme.com.au/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: 'for the purpose of: providing, modifying or improving the Services, including to train, develop and improve\n    models and algorithms used in connection with our Services'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.propertyme.com.au\n"
source_yaml_url: https://artifacts.apis.io/propertyme/ai-preferences/propertyme-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from PropertyMe's own page on 2026-11-10.
synthetic: false
tags:
- Real Estate
- Australia
- Property Management
- Rentals
- PropTech
- Tenancy
- Trust Accounting
- Inspection
- Maintenance
- Documents
- Payments
- New Zealand
---
