---
api_specs:
- filename: curie-catalog-api-openapi.yml
  format: yaml
  label: Curie Catalog API
  slug: curie-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curie/openapi/curie-catalog-api-openapi.yml
- filename: curie-products-api-openapi.yml
  format: yaml
  label: Curie Products API
  slug: curie-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curie/openapi/curie-products-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated means to scrape or extract data from the App beyond the provided APIs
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
    content_signals: true
    llms_txt_url: null
    x-probed: https://curie.co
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
name: Curie
provenance_date: '2026-11-09'
provider_name: Curie
provider_slug: curie
slug: curie-ai-preferences
source_date: '2026-11-09'
source_filename: curie-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chat.curie.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Curie\naid: curie\nurl: https://chat.curie.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated means to scrape or extract data from the App beyond the provided APIs\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://curie.co\n"
source_yaml_url: https://artifacts.apis.io/curie/ai-preferences/curie-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Curie's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Commerce
- E-Commerce
- Shopify
- Artificial Intelligence
- MCP
- Agentic Commerce
- Product Discovery
- 3D
---
