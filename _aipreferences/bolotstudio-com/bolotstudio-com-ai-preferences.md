---
api_specs:
- filename: bolotstudio-com-authentication-api-openapi.yml
  format: yaml
  label: Bolot Studio Authentication API
  slug: bolotstudio-com-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolotstudio-com/openapi/bolotstudio-com-authentication-api-openapi.yml
- filename: bolotstudio-com-discovery-api-openapi.yml
  format: yaml
  label: Bolot Studio Discovery API
  slug: bolotstudio-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolotstudio-com/openapi/bolotstudio-com-discovery-api-openapi.yml
- filename: bolotstudio-com-feeds-api-openapi.yml
  format: yaml
  label: Bolot Studio Feeds API
  slug: bolotstudio-com-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolotstudio-com/openapi/bolotstudio-com-feeds-api-openapi.yml
- filename: bolotstudio-com-mcp-api-openapi.yml
  format: yaml
  label: Bolot Studio MCP API
  slug: bolotstudio-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolotstudio-com/openapi/bolotstudio-com-mcp-api-openapi.yml
- filename: bolotstudio-com-products-api-openapi.yml
  format: yaml
  label: Bolot Studio Products API
  slug: bolotstudio-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bolotstudio-com/openapi/bolotstudio-com-products-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Ordinary public-search indexing and user-directed retrieval are governed separately by robots.txt and other site controls.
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
    llms_txt_url: https://bolotstudio.com/llms.txt
    x-probed: https://bolotstudio.com
  train_ai:
    stance: conditional
    text: conduct automated extraction, text and data mining or AI training contrary to rights expressly reserved under applicable law and machine-readable controls.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bolot Studio
provenance_date: '2026-11-09'
provider_name: Bolot Studio
provider_slug: bolotstudio-com
slug: bolotstudio-com-ai-preferences
source_date: '2026-11-09'
source_filename: bolotstudio-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bolotstudio.com/en/pages/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bolot Studio\naid: bolotstudio-com\nurl: https://bolotstudio.com/en/pages/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: conduct automated extraction, text and data mining or AI training contrary to rights expressly reserved\n    under applicable law and machine-readable controls.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Ordinary public-search indexing and user-directed retrieval are governed separately by robots.txt and\
  \ other\n    site controls.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://bolotstudio.com/llms.txt\n  x-probed: https://bolotstudio.com\n"
source_yaml_url: https://artifacts.apis.io/bolotstudio-com/ai-preferences/bolotstudio-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Bolot Studio's own page on 2026-11-09.
synthetic: false
tags:
- Print Shop
- Custom Prints
- E-Commerce
- Photography
- Aluminium
---
