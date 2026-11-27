---
api_specs:
- filename: shoppable-catalog-api-openapi.yml
  format: yaml
  label: Shoppable Catalog API
  slug: shoppable-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shoppable/openapi/shoppable-catalog-api-openapi.yml
- filename: shoppable-checkout-api-openapi.yml
  format: yaml
  label: Shoppable Checkout API
  slug: shoppable-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shoppable/openapi/shoppable-checkout-api-openapi.yml
- filename: shoppable-merchants-api-openapi.yml
  format: yaml
  label: Shoppable Merchants API
  slug: shoppable-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shoppable/openapi/shoppable-merchants-api-openapi.yml
- filename: shoppable-orderdata-api-openapi.yml
  format: yaml
  label: Shoppable OrderData API
  slug: shoppable-orderdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shoppable/openapi/shoppable-orderdata-api-openapi.yml
- filename: shoppable-orders-api-openapi.yml
  format: yaml
  label: Shoppable Orders API
  slug: shoppable-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shoppable/openapi/shoppable-orders-api-openapi.yml
- filename: shoppable-products-api-openapi.yml
  format: yaml
  label: Shoppable Products API
  slug: shoppable-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shoppable/openapi/shoppable-products-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not interfere with or attempt to interrupt the proper operation of the Services through the use of any virus, device, information collection or transmission mechanism, software or routine, or access or attempt to gain access to any data, files, or passwords related to the Services through hacking, password or data mining, or any other means.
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
    x-probed: https://shoppable.com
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
model: claude-sonnet-5-5
name: Shoppable
provenance_date: '2026-11-09'
provider_name: Shoppable
provider_slug: shoppable
slug: shoppable-ai-preferences
source_date: '2026-11-09'
source_filename: shoppable-ai-preferences.yml
source_heading: AI Preferences
source_page: https://about.shoppable.com/terms#terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Shoppable\naid: shoppable\nurl: https://about.shoppable.com/terms#terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-sonnet-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not interfere with or attempt to interrupt the proper operation of the Services through the use\n    of any virus, device, information collection or transmission mechanism, software or routine, or access or attempt\n    to gain access to any data, files, or passwords\
  \ related to the Services through hacking, password or data mining,\n    or any other means.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://shoppable.com\n"
source_yaml_url: https://artifacts.apis.io/shoppable/ai-preferences/shoppable-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Shoppable's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Commerce
- E-Commerce
- Checkout
- Catalog
- Payments
- Agentic Commerce
- MCP
- Embeddable Commerce
- Retail
---
