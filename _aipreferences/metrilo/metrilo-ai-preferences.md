---
api_specs:
- filename: metrilo-category-api-openapi.yml
  format: yaml
  label: Metrilo Category API
  slug: metrilo-category-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metrilo/openapi/metrilo-category-api-openapi.yml
- filename: metrilo-customer-api-openapi.yml
  format: yaml
  label: Metrilo Customer API
  slug: metrilo-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metrilo/openapi/metrilo-customer-api-openapi.yml
- filename: metrilo-order-api-openapi.yml
  format: yaml
  label: Metrilo Order API
  slug: metrilo-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metrilo/openapi/metrilo-order-api-openapi.yml
- filename: metrilo-product-api-openapi.yml
  format: yaml
  label: Metrilo Product API
  slug: metrilo-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metrilo/openapi/metrilo-product-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper or other technical means to access the Service or any content on the Service.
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
    x-probed: https://www.metrilo.com
  train_ai:
    stance: prohibited
    text: Metrilo is not using customer data for any purpose other than fulfilling the requested analytical and segmentational purposes requested by you (the Data Controller).
  train_genai:
    stance: prohibited
    text: Metrilo is not using customer data for any purpose other than fulfilling the requested analytical and segmentational purposes requested by you (the Data Controller).
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Metrilo
provenance_date: '2026-11-10'
provider_name: Metrilo
provider_slug: metrilo
slug: metrilo-ai-preferences
source_date: '2026-11-10'
source_filename: metrilo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.metrilo.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Metrilo\naid: metrilo\nurl: https://www.metrilo.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Metrilo is not using customer data for any purpose other than fulfilling the requested analytical and segmentational\n    purposes requested by you (the Data Controller).\ntrain_genai:\n  stance: prohibited\n  text: Metrilo is not using customer data for any purpose other than fulfilling the requested analytical and segmentational\n    purposes requested by you (the Data Controller).\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper or other technical means to access the Service or any content on the Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.metrilo.com\n"
source_yaml_url: https://artifacts.apis.io/metrilo/ai-preferences/metrilo-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Metrilo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- E-Commerce
- Analytics
- CRM
- Email Marketing
- Customer Retention
- Tracking
- Marketing
---
