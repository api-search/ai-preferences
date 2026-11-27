---
api_specs:
- filename: snappt-account-api-openapi.yml
  format: yaml
  label: Snappt Account API
  slug: snappt-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappt/openapi/snappt-account-api-openapi.yml
- filename: snappt-applicant-sessions-api-openapi.yml
  format: yaml
  label: Snappt Applicant Sessions API
  slug: snappt-applicant-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappt/openapi/snappt-applicant-sessions-api-openapi.yml
- filename: snappt-applicants-api-openapi.yml
  format: yaml
  label: Snappt Applicants API
  slug: snappt-applicants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappt/openapi/snappt-applicants-api-openapi.yml
- filename: snappt-id-verification-api-openapi.yml
  format: yaml
  label: Snappt ID Verification API
  slug: snappt-id-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappt/openapi/snappt-id-verification-api-openapi.yml
- filename: snappt-internal-idv-api-openapi.yml
  format: yaml
  label: Snappt Internal IDV API
  slug: snappt-internal-idv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappt/openapi/snappt-internal-idv-api-openapi.yml
- filename: snappt-properties-api-openapi.yml
  format: yaml
  label: Snappt Properties API
  slug: snappt-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappt/openapi/snappt-properties-api-openapi.yml
- filename: snappt-webhooks-api-openapi.yml
  format: yaml
  label: Snappt Webhooks API
  slug: snappt-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snappt/openapi/snappt-webhooks-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Access or search the Site by any means other than our publicly supported interfaces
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
    x-probed: https://snappt.com
  train_ai:
    stance: allowed
    text: use Aggregate Data to train, retrain, tune, validate, modify, update, or otherwise improve its technology or services
  train_genai:
    stance: allowed
    text: models (including large language models), neural networks, and other artificial intelligence tools or methodologies
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Snappt
provenance_date: '2026-11-10'
provider_name: Snappt
provider_slug: snappt
slug: snappt-ai-preferences
source_date: '2026-11-10'
source_filename: snappt-ai-preferences.yml
source_heading: AI Preferences
source_page: https://snappt.com/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Snappt\naid: snappt\nurl: https://snappt.com/terms-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: use Aggregate Data to train, retrain, tune, validate, modify, update, or otherwise improve its technology\n    or services\ntrain_genai:\n  stance: allowed\n  text: models (including large language models), neural networks, and other artificial intelligence tools or methodologies\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Access or search the Site by any means other\
  \ than our publicly supported interfaces\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://snappt.com\n"
source_yaml_url: https://artifacts.apis.io/snappt/ai-preferences/snappt-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Snappt's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fraud Prevention
- Document Verification
- Identity Verification
- Income Verification
- Property Management
- Multifamily
- Real Estate
- PropTech
- Tenant Screening
- Rental Applications
- Webhook
---
