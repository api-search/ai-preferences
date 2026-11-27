---
api_specs:
- filename: dailypay-accounts-api-openapi.yml
  format: yaml
  label: DailyPay Accounts API
  slug: dailypay-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypay/openapi/dailypay-accounts-api-openapi.yml
- filename: dailypay-card-tokenization-api-openapi.yml
  format: yaml
  label: DailyPay Card Tokenization API
  slug: dailypay-card-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypay/openapi/dailypay-card-tokenization-api-openapi.yml
- filename: dailypay-health-api-openapi.yml
  format: yaml
  label: DailyPay Health API
  slug: dailypay-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypay/openapi/dailypay-health-api-openapi.yml
- filename: dailypay-jobs-api-openapi.yml
  format: yaml
  label: DailyPay Jobs API
  slug: dailypay-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypay/openapi/dailypay-jobs-api-openapi.yml
- filename: dailypay-organizations-api-openapi.yml
  format: yaml
  label: DailyPay Organizations API
  slug: dailypay-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypay/openapi/dailypay-organizations-api-openapi.yml
- filename: dailypay-paychecks-api-openapi.yml
  format: yaml
  label: DailyPay Paychecks API
  slug: dailypay-paychecks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypay/openapi/dailypay-paychecks-api-openapi.yml
- filename: dailypay-people-api-openapi.yml
  format: yaml
  label: DailyPay People API
  slug: dailypay-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypay/openapi/dailypay-people-api-openapi.yml
- filename: dailypay-transfers-api-openapi.yml
  format: yaml
  label: DailyPay Transfers API
  slug: dailypay-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dailypay/openapi/dailypay-transfers-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: engage in or use any data mining, robots, scraping, or similar data gathering or extraction methods, except as expressly permitted by DailyPay.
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
    llms_txt_url: https://www.dailypay.com/llms.txt
    x-probed: https://www.dailypay.com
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
name: DailyPay
provenance_date: '2026-11-09'
provider_name: DailyPay
provider_slug: dailypay
slug: dailypay-ai-preferences
source_date: '2026-11-09'
source_filename: dailypay-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dailypay.com/en-us/legal/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DailyPay\naid: dailypay\nurl: https://www.dailypay.com/en-us/legal/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: engage in or use any data mining, robots, scraping, or similar data gathering or extraction methods, except\n    as expressly permitted by DailyPay.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.dailypay.com/llms.txt\n  x-probed: https://www.dailypay.com\n"
source_yaml_url: https://artifacts.apis.io/dailypay/ai-preferences/dailypay-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from DailyPay's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Payments
- Payroll
- Human Resources
- Earned Wage Access
- On-Demand Pay
- Financial Services
- Fintech
- Money Transfer
- Benefits
---
