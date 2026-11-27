---
api_specs:
- filename: emerge-authentication-api-openapi.yml
  format: yaml
  label: Emerge Authentication API
  slug: emerge-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-authentication-api-openapi.yml
- filename: emerge-awards-api-openapi.yml
  format: yaml
  label: Emerge Awards API
  slug: emerge-awards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-awards-api-openapi.yml
- filename: emerge-network-partners-api-openapi.yml
  format: yaml
  label: Emerge Network Partners API
  slug: emerge-network-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-network-partners-api-openapi.yml
- filename: emerge-opportunities-api-openapi.yml
  format: yaml
  label: Emerge Opportunities API
  slug: emerge-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-opportunities-api-openapi.yml
- filename: emerge-options-api-openapi.yml
  format: yaml
  label: Emerge Options API
  slug: emerge-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-options-api-openapi.yml
- filename: emerge-shipments-api-openapi.yml
  format: yaml
  label: Emerge Shipments API
  slug: emerge-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-shipments-api-openapi.yml
- filename: emerge-tender-api-openapi.yml
  format: yaml
  label: Emerge Tender API
  slug: emerge-tender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-tender-api-openapi.yml
- filename: emerge-tenders-api-openapi.yml
  format: yaml
  label: Emerge Tenders API
  slug: emerge-tenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-tenders-api-openapi.yml
- filename: emerge-webhooks-api-openapi.yml
  format: yaml
  label: Emerge Webhooks API
  slug: emerge-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emerge/openapi/emerge-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'If automating connectivity, you hereby agree: (A) not to provide access to the Emerge APIs unless authorized by Emerge'
  agent_onboarding:
    stance: conditional
    text: you will not in the Emerge Platform create a User account within the Emerge Platform using an MC Number not affiliated with you or your employer entity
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
    llms_txt_url: https://www.emergemarket.com/llms.txt
    x-probed: https://www.emergemarket.com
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
name: Emerge
provenance_date: '2026-11-09'
provider_name: Emerge
provider_slug: emerge
slug: emerge-ai-preferences
source_date: '2026-11-09'
source_filename: emerge-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.emergemarket.com/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Emerge\naid: emerge\nurl: https://www.emergemarket.com/legal/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: you will not in the Emerge Platform create a User account within the Emerge Platform using an MC Number\n    not affiliated with you or your employer entity\nagent_actions:\n  stance: conditional\n  text: 'If automating connectivity, you hereby agree: (A) not to provide access to the Emerge APIs unless authorized\n\
  \    by Emerge'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.emergemarket.com/llms.txt\n  x-probed: https://www.emergemarket.com\n"
source_yaml_url: https://artifacts.apis.io/emerge/ai-preferences/emerge-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Emerge's own page on 2026-11-09.
synthetic: false
tags:
- Freight
- Logistics
- Transportation
- Supply Chain
- Procurement
- Trucking
- Freight Marketplace
- Transportation Management
- Shipping
- rate-benchmarking
- Webhook
- B2B Marketplace
---
