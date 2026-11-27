---
api_specs:
- filename: pie-insurance-appetite-api-openapi.yml
  format: yaml
  label: Pie Insurance Appetite API
  slug: pie-insurance-appetite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pie-insurance/openapi/pie-insurance-appetite-api-openapi.yml
- filename: pie-insurance-classcodesearch-api-openapi.yml
  format: yaml
  label: Pie Insurance ClassCodeSearch API
  slug: pie-insurance-classcodesearch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pie-insurance/openapi/pie-insurance-classcodesearch-api-openapi.yml
- filename: pie-insurance-eligibility-api-openapi.yml
  format: yaml
  label: Pie Insurance Eligibility API
  slug: pie-insurance-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pie-insurance/openapi/pie-insurance-eligibility-api-openapi.yml
- filename: pie-insurance-priceindication-api-openapi.yml
  format: yaml
  label: Pie Insurance PriceIndication API
  slug: pie-insurance-priceindication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pie-insurance/openapi/pie-insurance-priceindication-api-openapi.yml
- filename: pie-insurance-quotedocument-api-openapi.yml
  format: yaml
  label: Pie Insurance QuoteDocument API
  slug: pie-insurance-quotedocument-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pie-insurance/openapi/pie-insurance-quotedocument-api-openapi.yml
- filename: pie-insurance-quotepdf-api-openapi.yml
  format: yaml
  label: Pie Insurance QuotePdf API
  slug: pie-insurance-quotepdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pie-insurance/openapi/pie-insurance-quotepdf-api-openapi.yml
- filename: pie-insurance-quotes-api-openapi.yml
  format: yaml
  label: Pie Insurance Quotes API
  slug: pie-insurance-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pie-insurance/openapi/pie-insurance-quotes-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use any “deep-link”, “page-scrape”, “robot”, “spider” or other automatic device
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
    x-probed: https://www.pieinsurance.com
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
name: Pie Insurance
provenance_date: '2026-11-10'
provider_name: Pie Insurance
provider_slug: pie-insurance
slug: pie-insurance-ai-preferences
source_date: '2026-11-10'
source_filename: pie-insurance-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pieinsurance.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pie Insurance\naid: pie-insurance\nurl: https://www.pieinsurance.com/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use any “deep-link”, “page-scrape”, “robot”, “spider” or other automatic device\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.pieinsurance.com\n"
source_yaml_url: https://artifacts.apis.io/pie-insurance/ai-preferences/pie-insurance-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Pie Insurance's own page on 2026-11-10.
synthetic: false
tags:
- Insurance
- Insurtech
- Workers Compensation
- Small Business
- Commercial Insurance
- Business Owners Policy
- Commercial Auto
- General Liability
- Professional Liability
- Agency Portal
- Partner API
- Quoting
- Bindings
---
