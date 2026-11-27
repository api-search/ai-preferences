---
api_specs:
- filename: starbucks-loyalty-api-openapi.yml
  format: yaml
  label: Starbucks Loyalty API
  slug: starbucks-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starbucks/openapi/starbucks-loyalty-api-openapi.yml
- filename: starbucks-menu-api-openapi.yml
  format: yaml
  label: Starbucks Menu API
  slug: starbucks-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starbucks/openapi/starbucks-menu-api-openapi.yml
- filename: starbucks-orders-api-openapi.yml
  format: yaml
  label: Starbucks Orders API
  slug: starbucks-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starbucks/openapi/starbucks-orders-api-openapi.yml
- filename: starbucks-status-api-openapi.yml
  format: yaml
  label: Starbucks Status API
  slug: starbucks-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starbucks/openapi/starbucks-status-api-openapi.yml
- filename: starbucks-stores-api-openapi.yml
  format: yaml
  label: Starbucks Stores API
  slug: starbucks-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starbucks/openapi/starbucks-stores-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: uses or launches any automated system, including without limitation, “robots,” “spiders,” or “offline readers,” to access Starbucks or Content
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
    x-probed: https://www.starbucks.com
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
name: Starbucks
provenance_date: '2026-11-10'
provider_name: Starbucks
provider_slug: starbucks
slug: starbucks-ai-preferences
source_date: '2026-11-10'
source_filename: starbucks-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.starbucks.com/terms/starbucks-terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Starbucks\naid: starbucks\nurl: https://www.starbucks.com/terms/starbucks-terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: uses or launches any automated system, including without limitation, “robots,” “spiders,” or “offline readers,”\n    to access Starbucks or Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n \
  \ ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.starbucks.com\n"
source_yaml_url: https://artifacts.apis.io/starbucks/ai-preferences/starbucks-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Starbucks's own page on 2026-11-10.
synthetic: false
tags:
- Coffee
- Food Service
- Loyalty
- Ordering
- Retail
- Fortune 500
- Restaurant
- Food and Beverage
---
