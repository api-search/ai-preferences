---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: This includes using bots or crawlers to retrieve data from our APIs.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://kroger.com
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
name: Kroger
provenance_date: '2026-11-09'
provider_name: Kroger
provider_slug: kroger
slug: kroger-ai-preferences
source_date: '2026-11-09'
source_filename: kroger-ai-preferences.yml
source_heading: AI Preferences
source_page: https://developer.kroger.com/documentation/public/getting-started/acceptable-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kroger\naid: kroger\nurl: https://developer.kroger.com/documentation/public/getting-started/acceptable-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: This includes using bots or crawlers to retrieve data from our APIs.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://kroger.com\n"
source_yaml_url: https://artifacts.apis.io/kroger/ai-preferences/kroger-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Kroger's own page on 2026-11-09.
synthetic: false
tags:
- Groceries
- Grocery Retail
- Retail
- E-Commerce
- Product Catalog
- Store Locations
- Shopping Cart
- Loyalty
- OAuth
- Partner API
- Fortune 100
- Authentication
---
