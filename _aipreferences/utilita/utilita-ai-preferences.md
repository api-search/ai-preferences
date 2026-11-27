---
api_specs:
- filename: utilita-components-api-openapi.yml
  format: yaml
  label: Utilita Components API
  slug: utilita-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilita/openapi/utilita-components-api-openapi.yml
- filename: utilita-incidents-api-openapi.yml
  format: yaml
  label: Utilita Incidents API
  slug: utilita-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilita/openapi/utilita-incidents-api-openapi.yml
- filename: utilita-scheduled-maintenance-api-openapi.yml
  format: yaml
  label: Utilita Scheduled Maintenance API
  slug: utilita-scheduled-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilita/openapi/utilita-scheduled-maintenance-api-openapi.yml
- filename: utilita-status-api-openapi.yml
  format: yaml
  label: Utilita Status API
  slug: utilita-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utilita/openapi/utilita-status-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: collect or harvest any information or data from the Website or our systems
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
    x-probed: https://utilita.co.uk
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
name: Utilita
provenance_date: '2026-11-10'
provider_name: Utilita
provider_slug: utilita
slug: utilita-ai-preferences
source_date: '2026-11-10'
source_filename: utilita-ai-preferences.yml
source_heading: AI Preferences
source_page: https://utilita.co.uk/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Utilita\naid: utilita\nurl: https://utilita.co.uk/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: collect or harvest any information or data from the Website or our systems\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://utilita.co.uk\n"
source_yaml_url: https://artifacts.apis.io/utilita/ai-preferences/utilita-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Utilita's own page on 2026-11-10.
synthetic: false
tags:
- Energy
- United Kingdom
- Utilities
- Electricity
- Gas
- Smart Metering
- Prepayment
- Energy Retail
- Status
- Operational Transparency
---
