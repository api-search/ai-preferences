---
api_specs:
- filename: loa-healthcare-pricing-api-entities-api-openapi.yml
  format: yaml
  label: Loa Healthcare Pricing API Entities API
  slug: loa-healthcare-pricing-api-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loa-healthcare-pricing-api/openapi/loa-healthcare-pricing-api-entities-api-openapi.yml
- filename: loa-healthcare-pricing-api-entity-analytics-api-openapi.yml
  format: yaml
  label: Loa Healthcare Pricing API Entity Analytics API
  slug: loa-healthcare-pricing-api-entity-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loa-healthcare-pricing-api/openapi/loa-healthcare-pricing-api-entity-analytics-api-openapi.yml
- filename: loa-healthcare-pricing-api-entity-updates-api-openapi.yml
  format: yaml
  label: Loa Healthcare Pricing API Entity Updates API
  slug: loa-healthcare-pricing-api-entity-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loa-healthcare-pricing-api/openapi/loa-healthcare-pricing-api-entity-updates-api-openapi.yml
- filename: loa-healthcare-pricing-api-prices-api-openapi.yml
  format: yaml
  label: Loa Healthcare Pricing API Prices API
  slug: loa-healthcare-pricing-api-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loa-healthcare-pricing-api/openapi/loa-healthcare-pricing-api-prices-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Loa Care also makes certain tools available through third-party AI platforms via the Model Context Protocol ("MCP").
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
    llms_txt_url: https://www.loacare.com/llms.txt
    x-probed: https://www.loacare.com
  train_ai:
    stance: prohibited
    text: Use output to train competing AI models or build a similar service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Loa Healthcare Pricing API
provenance_date: '2026-11-09'
provider_name: Loa Healthcare Pricing API
provider_slug: loa-healthcare-pricing-api
slug: loa-healthcare-pricing-api-ai-preferences
source_date: '2026-11-09'
source_filename: loa-healthcare-pricing-api-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.loacare.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Loa Healthcare Pricing API\naid: loa-healthcare-pricing-api\nurl: https://www.loacare.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Use output to train competing AI models or build a similar service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Loa Care also makes certain tools available through third-party AI platforms via the Model Context Protocol\n    (\"MCP\").\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.loacare.com/llms.txt\n  x-probed: https://www.loacare.com\n"
source_yaml_url: https://artifacts.apis.io/loa-healthcare-pricing-api/ai-preferences/loa-healthcare-pricing-api-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Loa Healthcare Pricing API's own page on 2026-11-09.
synthetic: false
tags:
- Healthcare
- Price Transparency
- medical pricing
- Hospitals
- Providers
- Provider Directory
- hospital prices
- CPT
- HCPCS
- MCP
- Agent-Native
- OpenAPI
- Llms.txt
---
