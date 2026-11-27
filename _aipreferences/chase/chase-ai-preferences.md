---
api_specs:
- filename: chase-rewards-balance-api-openapi.yml
  format: yaml
  label: Chase Rewards Balance API
  slug: rewards-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chase/openapi/chase-rewards-balance-api-openapi.yml
- filename: chase-accounts-api-openapi.yml
  format: yaml
  label: Chase Accounts API
  slug: chase-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chase/openapi/chase-accounts-api-openapi.yml
- filename: chase-consents-api-openapi.yml
  format: yaml
  label: Chase Consents API
  slug: chase-consents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chase/openapi/chase-consents-api-openapi.yml
- filename: chase-customers-api-openapi.yml
  format: yaml
  label: Chase Customers API
  slug: chase-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chase/openapi/chase-customers-api-openapi.yml
- filename: chase-enrollments-api-openapi.yml
  format: yaml
  label: Chase Enrollments API
  slug: chase-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chase/openapi/chase-enrollments-api-openapi.yml
- filename: chase-merchants-api-openapi.yml
  format: yaml
  label: Chase Merchants API
  slug: chase-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chase/openapi/chase-merchants-api-openapi.yml
- filename: chase-orders-api-openapi.yml
  format: yaml
  label: Chase Orders API
  slug: chase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chase/openapi/chase-orders-api-openapi.yml
- filename: chase-refunds-api-openapi.yml
  format: yaml
  label: Chase Refunds API
  slug: chase-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chase/openapi/chase-refunds-api-openapi.yml
- filename: chase-statements-api-openapi.yml
  format: yaml
  label: Chase Statements API
  slug: chase-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chase/openapi/chase-statements-api-openapi.yml
- filename: chase-tax-forms-api-openapi.yml
  format: yaml
  label: Chase Tax Forms API
  slug: chase-tax-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chase/openapi/chase-tax-forms-api-openapi.yml
- filename: chase-transactions-api-openapi.yml
  format: yaml
  label: Chase Transactions API
  slug: chase-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chase/openapi/chase-transactions-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree to access the Services manually by request and not to access or allow or cause any third party to gain access by any automated means, whether by or through any script, robot, software or any other device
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
    x-probed: https://www.chase.com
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
name: Chase
provenance_date: '2026-11-09'
provider_name: Chase
provider_slug: chase
slug: chase-ai-preferences
source_date: '2026-11-09'
source_filename: chase-ai-preferences.yml
source_heading: AI Preferences
source_page: https://developer.chase.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chase\naid: chase\nurl: https://developer.chase.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree to access the Services manually by request and not to access or allow or cause any third party\n    to gain access by any automated means, whether by or through any script, robot, software or any other device\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.chase.com\n"
source_yaml_url: https://artifacts.apis.io/chase/ai-preferences/chase-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Chase's own page on 2026-11-09.
synthetic: false
tags:
- Account Aggregation
- Banking
- Consent
- Credit Cards
- FDX
- Financial Services
- Loyalty
- Open Banking
- Pay with Points
- Rewards
- Consumer Banking
---
