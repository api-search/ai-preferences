---
api_specs:
- filename: rics-azurestorage-api-openapi.yml
  format: yaml
  label: RICS (Royal Institution of Chartered Surveyors) Azure Storage API
  slug: rics-azurestorage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rics/openapi/rics-azurestorage-api-openapi.yml
- filename: rics-olamerchantpost-api-openapi.yml
  format: yaml
  label: RICS (Royal Institution of Chartered Surveyors) Ola Merchant Post API
  slug: rics-olamerchantpost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rics/openapi/rics-olamerchantpost-api-openapi.yml
- filename: rics-payment-api-openapi.yml
  format: yaml
  label: RICS (Royal Institution of Chartered Surveyors) Payment API
  slug: rics-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rics/openapi/rics-payment-api-openapi.yml
- filename: rics-profile-api-openapi.yml
  format: yaml
  label: RICS (Royal Institution of Chartered Surveyors) Profile API
  slug: rics-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rics/openapi/rics-profile-api-openapi.yml
- filename: rics-regulation-api-openapi.yml
  format: yaml
  label: RICS (Royal Institution of Chartered Surveyors) Regulation API
  slug: rics-regulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rics/openapi/rics-regulation-api-openapi.yml
- filename: rics-surveywriter-api-openapi.yml
  format: yaml
  label: RICS (Royal Institution of Chartered Surveyors) Survey Writer API
  slug: rics-surveywriter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rics/openapi/rics-surveywriter-api-openapi.yml
- filename: rics-token-api-openapi.yml
  format: yaml
  label: RICS (Royal Institution of Chartered Surveyors) Token API
  slug: rics-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rics/openapi/rics-token-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not conduct, facilitate, authorise or permit any text or data mining or web scraping in relation to our site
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
    x-probed: https://www.rics.org
  train_ai:
    stance: prohibited
    text: including the development, training, fine-tuning or validation of AI systems or models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: RICS (Royal Institution of Chartered Surveyors)
provenance_date: '2026-11-10'
provider_name: RICS (Royal Institution of Chartered Surveyors)
provider_slug: rics
slug: rics-ai-preferences
source_date: '2026-11-10'
source_filename: rics-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rics.org/footer/rics-org-terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RICS (Royal Institution of Chartered Surveyors)\naid: rics\nurl: https://www.rics.org/footer/rics-org-terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: including the development, training, fine-tuning or validation of AI systems or models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You shall not conduct, facilitate, authorise or permit any text or data mining or web scraping in relation\n    to our site\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.rics.org\n"
source_yaml_url: https://artifacts.apis.io/rics/ai-preferences/rics-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from RICS (Royal Institution of Chartered Surveyors)'s own page on 2026-11-10.
synthetic: false
tags:
- Real Estate
- United Kingdom
- Industry Body
- Valuation
- Standards
- Surveying
- Property Measurement
- Regulations
- Construction
- PropTech
---
