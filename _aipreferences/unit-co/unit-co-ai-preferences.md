---
api_specs:
- filename: unit-co-accounts-api-openapi.yml
  format: yaml
  label: Unit Accounts API
  slug: unit-co-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-accounts-api-openapi.yml
- filename: unit-co-api-tokens-api-openapi.yml
  format: yaml
  label: Unit API Tokens API
  slug: unit-co-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-api-tokens-api-openapi.yml
- filename: unit-co-applications-api-openapi.yml
  format: yaml
  label: Unit Applications API
  slug: unit-co-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-applications-api-openapi.yml
- filename: unit-co-authorizations-api-openapi.yml
  format: yaml
  label: Unit Authorizations API
  slug: unit-co-authorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-authorizations-api-openapi.yml
- filename: unit-co-cards-api-openapi.yml
  format: yaml
  label: Unit Cards API
  slug: unit-co-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-cards-api-openapi.yml
- filename: unit-co-checks-api-openapi.yml
  format: yaml
  label: Unit Checks API
  slug: unit-co-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-checks-api-openapi.yml
- filename: unit-co-counterparties-api-openapi.yml
  format: yaml
  label: Unit Counterparties API
  slug: unit-co-counterparties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-counterparties-api-openapi.yml
- filename: unit-co-credit-and-repayments-api-openapi.yml
  format: yaml
  label: Unit Credit and Repayments API
  slug: unit-co-credit-and-repayments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-credit-and-repayments-api-openapi.yml
- filename: unit-co-customers-api-openapi.yml
  format: yaml
  label: Unit Customers API
  slug: unit-co-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-customers-api-openapi.yml
- filename: unit-co-events-api-openapi.yml
  format: yaml
  label: Unit Events API
  slug: unit-co-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-events-api-openapi.yml
- filename: unit-co-fees-and-rewards-api-openapi.yml
  format: yaml
  label: Unit Fees and Rewards API
  slug: unit-co-fees-and-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-fees-and-rewards-api-openapi.yml
- filename: unit-co-payments-api-openapi.yml
  format: yaml
  label: Unit Payments API
  slug: unit-co-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-payments-api-openapi.yml
- filename: unit-co-risk-and-fraud-api-openapi.yml
  format: yaml
  label: Unit Risk and Fraud API
  slug: unit-co-risk-and-fraud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-risk-and-fraud-api-openapi.yml
- filename: unit-co-statements-api-openapi.yml
  format: yaml
  label: Unit Statements API
  slug: unit-co-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-statements-api-openapi.yml
- filename: unit-co-tax-forms-api-openapi.yml
  format: yaml
  label: Unit Tax Forms API
  slug: unit-co-tax-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-tax-forms-api-openapi.yml
- filename: unit-co-transactions-api-openapi.yml
  format: yaml
  label: Unit Transactions API
  slug: unit-co-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-transactions-api-openapi.yml
- filename: unit-co-webhooks-api-openapi.yml
  format: yaml
  label: Unit Webhooks API
  slug: unit-co-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unit-co/openapi/unit-co-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any robot, spider, other automatic device, or manual process to access, monitor or copy our website without our prior written permission;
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
    llms_txt_url: https://www.unit.co/llms.txt
    x-probed: https://www.unit.co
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
name: Unit
provenance_date: '2026-11-10'
provider_name: Unit
provider_slug: unit-co
slug: unit-co-ai-preferences
source_date: '2026-11-10'
source_filename: unit-co-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.unit.co/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Unit\naid: unit-co\nurl: https://www.unit.co/terms-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any robot, spider, other automatic device, or manual process to access, monitor or copy our website\n    without our prior written permission;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://www.unit.co/llms.txt\n  x-probed: https://www.unit.co\n"
source_yaml_url: https://artifacts.apis.io/unit-co/ai-preferences/unit-co-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Unit's own page on 2026-11-10.
synthetic: false
tags:
- Fintech
- Banking as a Service
- Banking
- Payments
- Card Issuing
- ACH
- Lending
- JSON:API
- Embedded Finance
---
