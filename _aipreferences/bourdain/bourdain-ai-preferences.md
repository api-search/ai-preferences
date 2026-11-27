---
api_specs:
- filename: bourdain-acp-checkout-api-openapi.yml
  format: yaml
  label: Bourdain Acp Checkout API
  slug: bourdain-acp-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bourdain/openapi/bourdain-acp-checkout-api-openapi.yml
- filename: bourdain-acp-confirm-api-openapi.yml
  format: yaml
  label: Bourdain Acp Confirm API
  slug: bourdain-acp-confirm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bourdain/openapi/bourdain-acp-confirm-api-openapi.yml
- filename: bourdain-acp-payment-api-openapi.yml
  format: yaml
  label: Bourdain Acp Payment API
  slug: bourdain-acp-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bourdain/openapi/bourdain-acp-payment-api-openapi.yml
- filename: bourdain-acp-product-api-openapi.yml
  format: yaml
  label: Bourdain Acp Product API
  slug: bourdain-acp-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bourdain/openapi/bourdain-acp-product-api-openapi.yml
- filename: bourdain-acp-products-api-openapi.yml
  format: yaml
  label: Bourdain Acp Products API
  slug: bourdain-acp-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bourdain/openapi/bourdain-acp-products-api-openapi.yml
- filename: bourdain-mcp-server-api-openapi.yml
  format: yaml
  label: Bourdain Mcp Server API
  slug: bourdain-mcp-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bourdain/openapi/bourdain-mcp-server-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated systems to access the Platform without permission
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
    llms_txt_url: https://www.bourdain.io/llms.txt
    x-probed: https://bourdain.io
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
name: Bourdain
provenance_date: '2026-11-09'
provider_name: Bourdain
provider_slug: bourdain
slug: bourdain-ai-preferences
source_date: '2026-11-09'
source_filename: bourdain-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bourdain.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bourdain\naid: bourdain\nurl: https://www.bourdain.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated systems to access the Platform without permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.bourdain.io/llms.txt\n  x-probed: https://bourdain.io\n"
source_yaml_url: https://artifacts.apis.io/bourdain/ai-preferences/bourdain-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Bourdain's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Marketplace
- Trading Cards
- Artificial Intelligence
- E-Commerce
- Collectibles
---
