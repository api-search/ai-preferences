---
api_specs:
- filename: zazzle-create-a-product-api-openapi.yml
  format: yaml
  label: Zazzle Create a Product API
  slug: zazzle-create-a-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zazzle/openapi/zazzle-create-a-product-api-openapi.yml
- filename: zazzle-realview-api-openapi.yml
  format: yaml
  label: Zazzle Real View API
  slug: zazzle-realview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zazzle/openapi/zazzle-realview-api-openapi.yml
- filename: zazzle-vendor-api-openapi.yml
  format: yaml
  label: Zazzle Vendor API
  slug: zazzle-vendor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zazzle/openapi/zazzle-vendor-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use a manual or automatic device or process to retrieve, index
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: including but not limited to AI, machine learning, and data science purposes
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.zazzle.com
  train_ai:
    stance: prohibited
    text: use a manual or automatic device or process to retrieve, index, "data mine" or in any way reproduce or circumvent the navigational structure or presentation of the Site, including but not limited to AI, machine learning, and data science purposes
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Zazzle
provenance_date: '2026-11-10'
provider_name: Zazzle
provider_slug: zazzle
slug: zazzle-ai-preferences
source_date: '2026-11-10'
source_filename: zazzle-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.zazzle.com/terms/user_agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zazzle\naid: zazzle\nurl: https://www.zazzle.com/terms/user_agreement\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: use a manual or automatic device or process to retrieve, index, \"data mine\" or in any way reproduce or circumvent\n    the navigational structure or presentation of the Site, including but not limited to AI, machine learning, and\n    data science purposes\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: including but not limited to AI, machine learning, and data science purposes\nagent_onboarding:\n  stance: unstated\n\
  \  text: null\nagent_actions:\n  stance: prohibited\n  text: use a manual or automatic device or process to retrieve, index\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.zazzle.com\n"
source_yaml_url: https://artifacts.apis.io/zazzle/ai-preferences/zazzle-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Zazzle's own page on 2026-11-10.
synthetic: false
tags:
- Company
- E-Commerce
- Marketplace
- Print on Demand
- Manufacturing
- Retail
- Affiliates
- Custom Products
- Order Management
- Shipping
---
