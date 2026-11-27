---
api_specs:
- filename: natwest-account-access-api-openapi.yml
  format: yaml
  label: NatWest Group Account Access API
  slug: natwest-account-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-account-access-api-openapi.yml
- filename: natwest-accounts-api-openapi.yml
  format: yaml
  label: NatWest Group Accounts API
  slug: natwest-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-accounts-api-openapi.yml
- filename: natwest-balances-api-openapi.yml
  format: yaml
  label: NatWest Group Balances API
  slug: natwest-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-balances-api-openapi.yml
- filename: natwest-beneficiaries-api-openapi.yml
  format: yaml
  label: NatWest Group Beneficiaries API
  slug: natwest-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-beneficiaries-api-openapi.yml
- filename: natwest-direct-debits-api-openapi.yml
  format: yaml
  label: NatWest Group Direct Debits API
  slug: natwest-direct-debits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-direct-debits-api-openapi.yml
- filename: natwest-domestic-payments-api-openapi.yml
  format: yaml
  label: NatWest Group Domestic Payments API
  slug: natwest-domestic-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-domestic-payments-api-openapi.yml
- filename: natwest-domestic-scheduled-payments-api-openapi.yml
  format: yaml
  label: NatWest Group Domestic Scheduled Payments API
  slug: natwest-domestic-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-domestic-scheduled-payments-api-openapi.yml
- filename: natwest-domestic-standing-orders-api-openapi.yml
  format: yaml
  label: NatWest Group Domestic Standing Orders API
  slug: natwest-domestic-standing-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-domestic-standing-orders-api-openapi.yml
- filename: natwest-file-payments-api-openapi.yml
  format: yaml
  label: NatWest Group File Payments API
  slug: natwest-file-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-file-payments-api-openapi.yml
- filename: natwest-funds-confirmations-api-openapi.yml
  format: yaml
  label: NatWest Group Funds Confirmations API
  slug: natwest-funds-confirmations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-funds-confirmations-api-openapi.yml
- filename: natwest-international-payments-api-openapi.yml
  format: yaml
  label: NatWest Group International Payments API
  slug: natwest-international-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-international-payments-api-openapi.yml
- filename: natwest-international-scheduled-payments-api-openapi.yml
  format: yaml
  label: NatWest Group International Scheduled Payments API
  slug: natwest-international-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-international-scheduled-payments-api-openapi.yml
- filename: natwest-international-standing-orders-api-openapi.yml
  format: yaml
  label: NatWest Group International Standing Orders API
  slug: natwest-international-standing-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-international-standing-orders-api-openapi.yml
- filename: natwest-offers-api-openapi.yml
  format: yaml
  label: NatWest Group Offers API
  slug: natwest-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-offers-api-openapi.yml
- filename: natwest-parties-api-openapi.yml
  format: yaml
  label: NatWest Group Parties API
  slug: natwest-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-parties-api-openapi.yml
- filename: natwest-payment-details-api-openapi.yml
  format: yaml
  label: NatWest Group Payment Details API
  slug: natwest-payment-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-payment-details-api-openapi.yml
- filename: natwest-products-api-openapi.yml
  format: yaml
  label: NatWest Group Products API
  slug: natwest-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-products-api-openapi.yml
- filename: natwest-scheduled-payments-api-openapi.yml
  format: yaml
  label: NatWest Group Scheduled Payments API
  slug: natwest-scheduled-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-scheduled-payments-api-openapi.yml
- filename: natwest-standing-orders-api-openapi.yml
  format: yaml
  label: NatWest Group Standing Orders API
  slug: natwest-standing-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-standing-orders-api-openapi.yml
- filename: natwest-statements-api-openapi.yml
  format: yaml
  label: NatWest Group Statements API
  slug: natwest-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-statements-api-openapi.yml
- filename: natwest-transactions-api-openapi.yml
  format: yaml
  label: NatWest Group Transactions API
  slug: natwest-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natwest/openapi/natwest-transactions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: collect or harvest any information or data from the Sandbox
  agent_onboarding:
    stance: prohibited
    text: create User Accounts by automated means or under false or fraudulent pretences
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
    llms_txt_url: https://www.natwest.com/llms.txt
    x-probed: https://www.natwest.com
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
name: NatWest Group
provenance_date: '2026-11-10'
provider_name: NatWest Group
provider_slug: natwest
slug: natwest-ai-preferences
source_date: '2026-11-10'
source_filename: natwest-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bankofapis.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: NatWest Group\naid: natwest\nurl: https://www.bankofapis.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: create User Accounts by automated means or under false or fraudulent pretences\nagent_actions:\n  stance: prohibited\n  text: collect or harvest any information or data from the Sandbox\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://www.natwest.com/llms.txt\n  x-probed: https://www.natwest.com\n"
source_yaml_url: https://artifacts.apis.io/natwest/ai-preferences/natwest-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from NatWest Group's own page on 2026-11-10.
synthetic: false
tags:
- Banking
- Open Banking
- Financial Services
- Payments
- PSD2
- FAPI
- Fintech
- Account Information
---
