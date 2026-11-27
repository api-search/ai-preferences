---
api_specs:
- filename: barcodes-gg-account-api-openapi.yml
  format: yaml
  label: Barcodes.GG Account API
  slug: barcodes-gg-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barcodes-gg/openapi/barcodes-gg-account-api-openapi.yml
- filename: barcodes-gg-barcodes-api-openapi.yml
  format: yaml
  label: Barcodes.GG Barcodes API
  slug: barcodes-gg-barcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barcodes-gg/openapi/barcodes-gg-barcodes-api-openapi.yml
- filename: barcodes-gg-images-api-openapi.yml
  format: yaml
  label: Barcodes.GG Images API
  slug: barcodes-gg-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barcodes-gg/openapi/barcodes-gg-images-api-openapi.yml
- filename: barcodes-gg-legacy-v1-api-openapi.yml
  format: yaml
  label: Barcodes.GG Legacy v1 API
  slug: barcodes-gg-legacy-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barcodes-gg/openapi/barcodes-gg-legacy-v1-api-openapi.yml
- filename: barcodes-gg-products-api-openapi.yml
  format: yaml
  label: Barcodes.GG Products API
  slug: barcodes-gg-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barcodes-gg/openapi/barcodes-gg-products-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://barcodes.gg/llms.txt
    x-probed: https://barcodes.gg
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
name: Barcodes.GG
provenance_date: '2026-11-09'
provider_name: Barcodes.GG
provider_slug: barcodes-gg
slug: barcodes-gg-ai-preferences
source_date: '2026-11-09'
source_filename: barcodes-gg-ai-preferences.yml
source_heading: AI Preferences
source_page: https://barcodes.gg/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Barcodes.GG\naid: barcodes-gg\nurl: https://barcodes.gg/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using\n    any data mining, robots, or similar data gathering and extraction tools.\nagent_purchases:\n  stance: prohibited\n\
  \  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://barcodes.gg/llms.txt\n  x-probed: https://barcodes.gg\n"
source_yaml_url: https://artifacts.apis.io/barcodes-gg/ai-preferences/barcodes-gg-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Barcodes.GG's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Barcodes
- Sneaker
- Streetwear
---
