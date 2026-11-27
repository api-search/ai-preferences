---
api_specs:
- filename: pinch-openapi-generated.yml
  format: yaml
  label: Pinch API
  slug: pinch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/_ae-authored/pinch-openapi-generated.yml
- filename: pinch-calculate-fees-api-openapi.yml
  format: yaml
  label: Pinch Calculate Fees API
  slug: pinch-calculate-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-calculate-fees-api-openapi.yml
- filename: pinch-connect-api-openapi.yml
  format: yaml
  label: Pinch Connect API
  slug: pinch-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-connect-api-openapi.yml
- filename: pinch-fees-api-openapi.yml
  format: yaml
  label: Pinch Fees API
  slug: pinch-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-fees-api-openapi.yml
- filename: pinch-merchants-api-openapi.yml
  format: yaml
  label: Pinch Merchants API
  slug: pinch-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-merchants-api-openapi.yml
- filename: pinch-payers-api-openapi.yml
  format: yaml
  label: Pinch Payers API
  slug: pinch-payers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-payers-api-openapi.yml
- filename: pinch-payment-links-api-openapi.yml
  format: yaml
  label: Pinch Payment Links API
  slug: pinch-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-payment-links-api-openapi.yml
- filename: pinch-payments-api-openapi.yml
  format: yaml
  label: Pinch Payments API
  slug: pinch-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-payments-api-openapi.yml
- filename: pinch-plans-api-openapi.yml
  format: yaml
  label: Pinch Plans API
  slug: pinch-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-plans-api-openapi.yml
- filename: pinch-refund-api-openapi.yml
  format: yaml
  label: Pinch Refund API
  slug: pinch-refund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-refund-api-openapi.yml
- filename: pinch-refunds-api-openapi.yml
  format: yaml
  label: Pinch Refunds API
  slug: pinch-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-refunds-api-openapi.yml
- filename: pinch-sources-api-openapi.yml
  format: yaml
  label: Pinch Sources API
  slug: pinch-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-sources-api-openapi.yml
- filename: pinch-subscriptions-api-openapi.yml
  format: yaml
  label: Pinch Subscriptions API
  slug: pinch-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-subscriptions-api-openapi.yml
- filename: pinch-test-api-openapi.yml
  format: yaml
  label: Pinch Test API
  slug: pinch-test-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-test-api-openapi.yml
- filename: pinch-transfers-api-openapi.yml
  format: yaml
  label: Pinch Transfers API
  slug: pinch-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-transfers-api-openapi.yml
- filename: pinch-webhooks-api-openapi.yml
  format: yaml
  label: Pinch Webhooks API
  slug: pinch-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinch/openapi/pinch-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Using any "deep-link", "page-scrape", "robot", "spider", data mining tools, data gathering and extraction tools, or other automatic device, program, algorithm or methodology, to (1) access, acquire, copy or monitor any portion of the Site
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
    llms_txt_url: https://www.bookpinch.com/llms.txt
    x-probed: https://bookpinch.com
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
name: Pinch
provenance_date: '2026-11-10'
provider_name: Pinch
provider_slug: pinch
slug: pinch-ai-preferences
source_date: '2026-11-10'
source_filename: pinch-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bookpinch.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pinch\naid: pinch\nurl: https://www.bookpinch.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Using any \"deep-link\", \"page-scrape\", \"robot\", \"spider\", data mining tools, data gathering and extraction\n    tools, or other automatic device, program, algorithm or methodology, to (1) access, acquire, copy or monitor\n    any portion of the Site\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.bookpinch.com/llms.txt\n  x-probed: https://bookpinch.com\n"
source_yaml_url: https://artifacts.apis.io/pinch/ai-preferences/pinch-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Pinch's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Payments
- Medical Spa
- Health Tech
---
