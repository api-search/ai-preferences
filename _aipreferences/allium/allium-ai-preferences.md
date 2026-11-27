---
api_specs:
- filename: allium-explorer-api-openapi.yml
  format: yaml
  label: Allium Explorer API
  slug: allium-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allium/openapi/allium-explorer-api-openapi.yml
- filename: allium-ping-api-openapi.yml
  format: yaml
  label: Allium Ping API
  slug: allium-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allium/openapi/allium-ping-api-openapi.yml
- filename: allium-polygon-api-openapi.yml
  format: yaml
  label: Allium Polygon API
  slug: allium-polygon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/allium/openapi/allium-polygon-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: access or use the Service through any automated means, or at any volume or frequency exceeding the rate limits, query volumes, or usage parameters set forth in the applicable Order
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
    llms_txt_url: https://www.allium.so/llms.txt
    x-probed: https://allium.so
  train_ai:
    stance: conditional
    text: use any portion of the Service, Software, or Output as a component of or as a basis for any product, service, offering, application, model, or material offered for rent, sale, license, or distribution
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Allium
provenance_date: '2026-11-09'
provider_name: Allium
provider_slug: allium
slug: allium-ai-preferences
source_date: '2026-11-09'
source_filename: allium-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.allium.so/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Allium\naid: allium\nurl: https://www.allium.so/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use any portion of the Service, Software, or Output as a component of or as a basis for any product, service,\n    offering, application, model, or material offered for rent, sale, license, or distribution\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: access or use the Service through any automated means, or at any volume or frequency exceeding\
  \ the rate\n    limits, query volumes, or usage parameters set forth in the applicable Order\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.allium.so/llms.txt\n  x-probed: https://allium.so\n"
source_yaml_url: https://artifacts.apis.io/allium/ai-preferences/allium-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Allium's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data Analytics
- Blockchain
- Cryptocurrency
- Web3
- Data Infrastructure
- Real-Time Data
- Stablecoins
- DeFi
- Machine Payments
---
