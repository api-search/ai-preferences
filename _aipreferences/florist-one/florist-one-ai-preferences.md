---
api_specs:
- filename: florist-one-affiliate-api-openapi.yml
  format: yaml
  label: Florist One Affiliate API
  slug: florist-one-affiliate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/florist-one/openapi/florist-one-affiliate-api-openapi.yml
- filename: florist-one-flowershop-api-openapi.yml
  format: yaml
  label: Florist One FlowerShop API
  slug: florist-one-flowershop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/florist-one/openapi/florist-one-flowershop-api-openapi.yml
- filename: florist-one-giftbaskets-api-openapi.yml
  format: yaml
  label: Florist One GiftBaskets API
  slug: florist-one-giftbaskets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/florist-one/openapi/florist-one-giftbaskets-api-openapi.yml
- filename: florist-one-shopping-cart-api-openapi.yml
  format: yaml
  label: Florist One Shopping Cart API
  slug: florist-one-shopping-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/florist-one/openapi/florist-one-shopping-cart-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any automated system, such as “robots” or “spiders,” to access Provider’s systems, Licensed Materials or Ecommerce Services significantly faster than a human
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
    x-probed: https://www.floristone.com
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
name: Florist One
provenance_date: '2026-11-09'
provider_name: Florist One
provider_slug: florist-one
slug: florist-one-ai-preferences
source_date: '2026-11-09'
source_filename: florist-one-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.floristone.com/api/print_api_legal/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Florist One\naid: florist-one\nurl: https://www.floristone.com/api/print_api_legal/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any automated system, such as “robots” or “spiders,” to access Provider’s systems, Licensed Materials\n    or Ecommerce Services significantly faster than a human\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.floristone.com\n"
source_yaml_url: https://artifacts.apis.io/florist-one/ai-preferences/florist-one-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Florist One's own page on 2026-11-09.
synthetic: false
tags:
- Delivery
- E-Commerce
- Florists
- Flowers
- Gifts
---
