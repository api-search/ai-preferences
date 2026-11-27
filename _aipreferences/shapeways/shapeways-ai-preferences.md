---
api_specs:
- filename: shapeways-cart-api-openapi.yml
  format: yaml
  label: Shapeways Cart API
  slug: shapeways-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeways/openapi/shapeways-cart-api-openapi.yml
- filename: shapeways-materials-api-openapi.yml
  format: yaml
  label: Shapeways Materials API
  slug: shapeways-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeways/openapi/shapeways-materials-api-openapi.yml
- filename: shapeways-models-api-openapi.yml
  format: yaml
  label: Shapeways Models API
  slug: shapeways-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeways/openapi/shapeways-models-api-openapi.yml
- filename: shapeways-orders-api-openapi.yml
  format: yaml
  label: Shapeways Orders API
  slug: shapeways-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shapeways/openapi/shapeways-orders-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated software or scripts to create multiple accounts, automate searches, or scrape data from the Site;
  agent_onboarding:
    stance: prohibited
    text: Use automated software or scripts to create multiple accounts, automate searches, or scrape data from the Site;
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
    x-probed: https://www.shapeways.com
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
name: Shapeways
provenance_date: '2026-11-10'
provider_name: Shapeways
provider_slug: shapeways
slug: shapeways-ai-preferences
source_date: '2026-11-10'
source_filename: shapeways-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.shapeways.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Shapeways\naid: shapeways\nurl: https://www.shapeways.com/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Use automated software or scripts to create multiple accounts, automate searches, or scrape data from the\n    Site;\nagent_actions:\n  stance: prohibited\n  text: Use automated software or scripts to create multiple accounts, automate searches, or scrape data from the\n    Site;\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.shapeways.com\n"
source_yaml_url: https://artifacts.apis.io/shapeways/ai-preferences/shapeways-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Shapeways's own page on 2026-11-10.
synthetic: false
tags:
- Company
- 3D Printing
- Manufacturing
- Prototyping
- Hardware
- Fulfillment
- E-Commerce
---
