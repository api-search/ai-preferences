---
api_specs:
- filename: lendapi-amortization-api-openapi.yml
  format: yaml
  label: LendAPI Amortization API
  slug: lendapi-amortization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendapi/openapi/lendapi-amortization-api-openapi.yml
- filename: lendapi-application-api-openapi.yml
  format: yaml
  label: LendAPI Application API
  slug: lendapi-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendapi/openapi/lendapi-application-api-openapi.yml
- filename: lendapi-credit-risk-api-openapi.yml
  format: yaml
  label: LendAPI Credit Risk API
  slug: lendapi-credit-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendapi/openapi/lendapi-credit-risk-api-openapi.yml
- filename: lendapi-decision-api-openapi.yml
  format: yaml
  label: LendAPI Decision API
  slug: lendapi-decision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendapi/openapi/lendapi-decision-api-openapi.yml
- filename: lendapi-decisions-api-openapi.yml
  format: yaml
  label: LendAPI Decisions API
  slug: lendapi-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendapi/openapi/lendapi-decisions-api-openapi.yml
- filename: lendapi-get-app-credit-report-api-openapi.yml
  format: yaml
  label: LendAPI Get App Credit Report API
  slug: lendapi-get-app-credit-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendapi/openapi/lendapi-get-app-credit-report-api-openapi.yml
- filename: lendapi-outcomes-api-openapi.yml
  format: yaml
  label: LendAPI Outcomes API
  slug: lendapi-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendapi/openapi/lendapi-outcomes-api-openapi.yml
- filename: lendapi-page-submit-api-openapi.yml
  format: yaml
  label: LendAPI Page Submit API
  slug: lendapi-page-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendapi/openapi/lendapi-page-submit-api-openapi.yml
- filename: lendapi-pricing-engine-api-openapi.yml
  format: yaml
  label: LendAPI Pricing Engine API
  slug: lendapi-pricing-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendapi/openapi/lendapi-pricing-engine-api-openapi.yml
- filename: lendapi-pricing-engines-api-openapi.yml
  format: yaml
  label: LendAPI Pricing Engines API
  slug: lendapi-pricing-engines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendapi/openapi/lendapi-pricing-engines-api-openapi.yml
- filename: lendapi-sub-tenant-api-openapi.yml
  format: yaml
  label: LendAPI Sub Tenant API
  slug: lendapi-sub-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendapi/openapi/lendapi-sub-tenant-api-openapi.yml
- filename: lendapi-sub-tenants-api-openapi.yml
  format: yaml
  label: LendAPI Sub Tenants API
  slug: lendapi-sub-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendapi/openapi/lendapi-sub-tenants-api-openapi.yml
- filename: lendapi-variable-api-openapi.yml
  format: yaml
  label: LendAPI Variable API
  slug: lendapi-variable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendapi/openapi/lendapi-variable-api-openapi.yml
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
    x-probed: https://lendapi.com
  train_ai:
    stance: conditional
    text: LendAPI may process Client Data solely to provide and improve the Service and in accordance with applicable law.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: LendAPI
provenance_date: '2026-11-09'
provider_name: LendAPI
provider_slug: lendapi
slug: lendapi-ai-preferences
source_date: '2026-11-09'
source_filename: lendapi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.lendapi.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LendAPI\naid: lendapi\nurl: https://www.lendapi.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: LendAPI may process Client Data solely to provide and improve the Service and in accordance with applicable\n    law.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://lendapi.com\n"
source_yaml_url: https://artifacts.apis.io/lendapi/ai-preferences/lendapi-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from LendAPI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Lending
- Loan Origination
- Financial Services
- Fintech
- Embedded Finance
- Underwriting
- Decision Engine
- Credit
- Banking
- Account Opening
- KYC
- KYB
- Buy Now Pay Later
- Point-of-Sale
---
