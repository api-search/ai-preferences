---
api_specs:
- filename: seel-bill-api-openapi.yml
  format: yaml
  label: Seel Bill API
  slug: seel-bill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-bill-api-openapi.yml
- filename: seel-claim-api-openapi.yml
  format: yaml
  label: Seel Claim API
  slug: seel-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-claim-api-openapi.yml
- filename: seel-contract-api-openapi.yml
  format: yaml
  label: Seel Contract API
  slug: seel-contract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-contract-api-openapi.yml
- filename: seel-event-api-openapi.yml
  format: yaml
  label: Seel Event API
  slug: seel-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-event-api-openapi.yml
- filename: seel-fulfillment-api-openapi.yml
  format: yaml
  label: Seel Fulfillment API
  slug: seel-fulfillment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-fulfillment-api-openapi.yml
- filename: seel-merchant-api-openapi.yml
  format: yaml
  label: Seel Merchant API
  slug: seel-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-merchant-api-openapi.yml
- filename: seel-order-api-openapi.yml
  format: yaml
  label: Seel Order API
  slug: seel-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-order-api-openapi.yml
- filename: seel-product-api-openapi.yml
  format: yaml
  label: Seel Product API
  slug: seel-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-product-api-openapi.yml
- filename: seel-quote-api-openapi.yml
  format: yaml
  label: Seel Quote API
  slug: seel-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seel/openapi/seel-quote-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: attempt to access or search the Services or download content from the Services using any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other than the software and/or search agents provided by Seel or other generally available third-party web browsers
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
    llms_txt_url: https://www.seel.com/llms.txt
    x-probed: https://seel.com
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
name: Seel
provenance_date: '2026-11-10'
provider_name: Seel
provider_slug: seel
slug: seel-ai-preferences
source_date: '2026-11-10'
source_filename: seel-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.seel.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Seel\naid: seel\nurl: https://www.seel.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: attempt to access or search the Services or download content from the Services using any engine, software,\n    tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other\n    than the software and/or search agents provided\
  \ by Seel or other generally available third-party web browsers\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.seel.com/llms.txt\n  x-probed: https://seel.com\n"
source_yaml_url: https://artifacts.apis.io/seel/ai-preferences/seel-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Seel's own page on 2026-11-10.
synthetic: false
tags:
- Company
- E-Commerce
- Insurance
- Post-Purchase
- Returns
- Extended Warranty
- Fraud Prevention
- Payments
---
