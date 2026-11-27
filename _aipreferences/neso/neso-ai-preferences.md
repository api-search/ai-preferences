---
api_specs:
- filename: neso-datastore-api-openapi.yml
  format: yaml
  label: National Energy System Operator (NESO) Datastore API
  slug: neso-datastore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neso/openapi/neso-datastore-api-openapi.yml
- filename: neso-discovery-api-openapi.yml
  format: yaml
  label: National Energy System Operator (NESO) Discovery API
  slug: neso-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neso/openapi/neso-discovery-api-openapi.yml
- filename: neso-metadata-api-openapi.yml
  format: yaml
  label: National Energy System Operator (NESO) Metadata API
  slug: neso-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neso/openapi/neso-metadata-api-openapi.yml
- filename: neso-search-api-openapi.yml
  format: yaml
  label: National Energy System Operator (NESO) Search API
  slug: neso-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neso/openapi/neso-search-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: National Energy System Operator applies a rate limit and may block applications that make a large number of calls to the API.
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
    x-probed: https://www.neso.energy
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
name: National Energy System Operator (NESO)
provenance_date: '2026-11-10'
provider_name: National Energy System Operator (NESO)
provider_slug: neso
slug: neso-ai-preferences
source_date: '2026-11-10'
source_filename: neso-ai-preferences.yml
source_heading: AI Preferences
source_page: https://github.com/carbon-intensity/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: National Energy System Operator (NESO)\naid: neso\nurl: https://github.com/carbon-intensity/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: National Energy System Operator applies a rate limit and may block applications that make a large number\n    of calls to the API.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://www.neso.energy\n"
source_yaml_url: https://artifacts.apis.io/neso/ai-preferences/neso-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from National Energy System Operator (NESO)'s own page on 2026-11-10.
synthetic: false
tags:
- Energy
- United Kingdom
- Electricity
- Energy Markets
- Grid
- Open Data
- Carbon
- Renewables
- Gas
- Demand Response
- Carbon Intensity
---
