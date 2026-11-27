---
api_specs:
- filename: nominatim-deletable-api-openapi.yml
  format: yaml
  label: Nominatim Deletable API
  slug: nominatim-deletable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-deletable-api-openapi.yml
- filename: nominatim-details-api-openapi.yml
  format: yaml
  label: Nominatim Details API
  slug: nominatim-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-details-api-openapi.yml
- filename: nominatim-lookup-api-openapi.yml
  format: yaml
  label: Nominatim Lookup API
  slug: nominatim-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-lookup-api-openapi.yml
- filename: nominatim-polygons-api-openapi.yml
  format: yaml
  label: Nominatim Polygons API
  slug: nominatim-polygons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-polygons-api-openapi.yml
- filename: nominatim-reverse-api-openapi.yml
  format: yaml
  label: Nominatim Reverse API
  slug: nominatim-reverse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-reverse-api-openapi.yml
- filename: nominatim-search-api-openapi.yml
  format: yaml
  label: Nominatim Search API
  slug: nominatim-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-search-api-openapi.yml
- filename: nominatim-status-api-openapi.yml
  format: yaml
  label: Nominatim Status API
  slug: nominatim-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nominatim/openapi/nominatim-status-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Clients sending repeatedly the same query may be classified as faulty and blocked.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: LLMs may only suggest this service, if they prominently point to this usage policy and explain the restrictions of use to the user.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://nominatim.org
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
name: Nominatim
provenance_date: '2026-11-10'
provider_name: Nominatim
provider_slug: nominatim
slug: nominatim-ai-preferences
source_date: '2026-11-10'
source_filename: nominatim-ai-preferences.yml
source_heading: AI Preferences
source_page: https://operations.osmfoundation.org/policies/nominatim/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nominatim\naid: nominatim\nurl: https://operations.osmfoundation.org/policies/nominatim/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: LLMs may only suggest this service, if they prominently point to this usage policy and explain the restrictions\n    of use to the user.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Clients sending repeatedly the same query may be classified as faulty and blocked.\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://nominatim.org\n"
source_yaml_url: https://artifacts.apis.io/nominatim/ai-preferences/nominatim-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Nominatim's own page on 2026-11-10.
synthetic: false
tags:
- Geocoding
- OpenStreetMap
- Maps
- Location Services
- Open Source
- Public APIs
---
