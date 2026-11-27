---
api_specs:
- filename: ozow-banks-api-openapi.yml
  format: yaml
  label: Ozow Banks API
  slug: ozow-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozow/openapi/ozow-banks-api-openapi.yml
- filename: ozow-payments-api-openapi.yml
  format: yaml
  label: Ozow Payments API
  slug: ozow-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozow/openapi/ozow-payments-api-openapi.yml
- filename: ozow-refunds-api-openapi.yml
  format: yaml
  label: Ozow Refunds API
  slug: ozow-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozow/openapi/ozow-refunds-api-openapi.yml
- filename: ozow-transactions-api-openapi.yml
  format: yaml
  label: Ozow Transactions API
  slug: ozow-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozow/openapi/ozow-transactions-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to run any robot, spider, site search or retrieval application, or other automated device, process or means to access, retrieve, scrape, or index the Website or any Content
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
    x-probed: https://ozow.com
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
name: Ozow
provenance_date: '2026-11-10'
provider_name: Ozow
provider_slug: ozow
slug: ozow-ai-preferences
source_date: '2026-11-10'
source_filename: ozow-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ozow.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ozow\naid: ozow\nurl: https://ozow.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: to run any robot, spider, site search or retrieval application, or other automated device, process or means\n    to access, retrieve, scrape, or index the Website or any Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ozow.com\n"
source_yaml_url: https://artifacts.apis.io/ozow/ai-preferences/ozow-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Ozow's own page on 2026-11-10.
synthetic: false
tags:
- Payments
- Instant EFT
- Pay by Bank
- Fintech
- South Africa
---
