---
api_specs:
- filename: canal-csv-api-openapi.yml
  format: yaml
  label: Canal CSV API
  slug: canal-csv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-csv-api-openapi.yml
- filename: canal-fulfillments-api-openapi.yml
  format: yaml
  label: Canal Fulfillments API
  slug: canal-fulfillments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-fulfillments-api-openapi.yml
- filename: canal-markets-api-openapi.yml
  format: yaml
  label: Canal Markets API
  slug: canal-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-markets-api-openapi.yml
- filename: canal-max-shipping-rates-api-openapi.yml
  format: yaml
  label: Canal Max Shipping Rates API
  slug: canal-max-shipping-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-max-shipping-rates-api-openapi.yml
- filename: canal-orders-api-openapi.yml
  format: yaml
  label: Canal Orders API
  slug: canal-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-orders-api-openapi.yml
- filename: canal-product-sets-api-openapi.yml
  format: yaml
  label: Canal Product Sets API
  slug: canal-product-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-product-sets-api-openapi.yml
- filename: canal-products-api-openapi.yml
  format: yaml
  label: Canal Products API
  slug: canal-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-products-api-openapi.yml
- filename: canal-refunds-api-openapi.yml
  format: yaml
  label: Canal Refunds API
  slug: canal-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-refunds-api-openapi.yml
- filename: canal-returns-api-openapi.yml
  format: yaml
  label: Canal Returns API
  slug: canal-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-returns-api-openapi.yml
- filename: canal-selection-api-openapi.yml
  format: yaml
  label: Canal Selection API
  slug: canal-selection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-selection-api-openapi.yml
- filename: canal-shipping-api-openapi.yml
  format: yaml
  label: Canal Shipping API
  slug: canal-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-shipping-api-openapi.yml
- filename: canal-shipping-rates-api-openapi.yml
  format: yaml
  label: Canal Shipping Rates API
  slug: canal-shipping-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-shipping-rates-api-openapi.yml
- filename: canal-shops-api-openapi.yml
  format: yaml
  label: Canal Shops API
  slug: canal-shops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-shops-api-openapi.yml
- filename: canal-tax-and-shipping-api-openapi.yml
  format: yaml
  label: Canal Tax And Shipping API
  slug: canal-tax-and-shipping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-tax-and-shipping-api-openapi.yml
- filename: canal-tax-api-openapi.yml
  format: yaml
  label: Canal Tax API
  slug: canal-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-tax-api-openapi.yml
- filename: canal-variants-api-openapi.yml
  format: yaml
  label: Canal Variants API
  slug: canal-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-variants-api-openapi.yml
- filename: canal-webhooks-api-openapi.yml
  format: yaml
  label: Canal Webhooks API
  slug: canal-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/canal/openapi/canal-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: manually or with any engine, automated program, software, tool, agent, device, mechanism (including robots, spiders, web crawlers, extraction software, data mining tools, automated process and/or other devices)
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
    x-probed: https://www.shopcanal.com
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
name: Canal
provenance_date: '2026-11-09'
provider_name: Canal
provider_slug: canal
slug: canal-ai-preferences
source_date: '2026-11-09'
source_filename: canal-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rokt.com/policies/terms-for-rokt-catalog-for-brands
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Canal\naid: canal\nurl: https://www.rokt.com/policies/terms-for-rokt-catalog-for-brands\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: manually or with any engine, automated program, software, tool, agent, device, mechanism (including robots,\n    spiders, web crawlers, extraction software, data mining tools, automated process and/or other devices)\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.shopcanal.com\n"
source_yaml_url: https://artifacts.apis.io/canal/ai-preferences/canal-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Canal's own page on 2026-11-09.
synthetic: false
tags:
- Company
- E-Commerce
- Dropshipping
- Marketplace
- Commerce
- Retail
- Fulfillment
- Order
- Product
- Webhook
---
