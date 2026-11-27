---
api_specs:
- filename: trucksmarter-loads-api-openapi.yml
  format: yaml
  label: TruckSmarter Loads API
  slug: trucksmarter-loads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trucksmarter/openapi/trucksmarter-loads-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: By using the Services, you authorize a virtual agent or agents to take Actions on your behalf and based on your Input.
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
    x-probed: https://www.trucksmarter.com
  train_ai:
    stance: allowed
    text: including to develop, train, or enhance artificial intelligence or machine learning models that are part of the Services
  train_genai:
    stance: allowed
    text: We may use Content to provide, maintain, and improve the Services and to develop other products and services, including training our models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TruckSmarter
provenance_date: '2026-11-10'
provider_name: TruckSmarter
provider_slug: trucksmarter
slug: trucksmarter-ai-preferences
source_date: '2026-11-10'
source_filename: trucksmarter-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.trucksmarter.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TruckSmarter\naid: trucksmarter\nurl: https://www.trucksmarter.com/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: including to develop, train, or enhance artificial intelligence or machine learning models that are part\n    of the Services\ntrain_genai:\n  stance: allowed\n  text: We may use Content to provide, maintain, and improve the Services and to develop other products and services,\n    including training our models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n\
  \  text: By using the Services, you authorize a virtual agent or agents to take Actions on your behalf and based\n    on your Input.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.trucksmarter.com\n"
source_yaml_url: https://artifacts.apis.io/trucksmarter/ai-preferences/trucksmarter-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from TruckSmarter's own page on 2026-11-10.
synthetic: false
tags:
- Trucking
- Freight
- Logistics
- Load Board
- Transportation
- Dispatch
- Fuel
- Factoring
---
