---
api_specs:
- filename: tryrook-io-client-uuid-api-openapi.yml
  format: yaml
  label: ROOK Client Uuid API
  slug: tryrook-io-client-uuid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrook-io/openapi/tryrook-io-client-uuid-api-openapi.yml
- filename: tryrook-io-extraction-app-api-openapi.yml
  format: yaml
  label: ROOK Extraction App API
  slug: tryrook-io-extraction-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrook-io/openapi/tryrook-io-extraction-app-api-openapi.yml
- filename: tryrook-io-user-id-api-openapi.yml
  format: yaml
  label: ROOK User Id API
  slug: tryrook-io-user-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrook-io/openapi/tryrook-io-user-id-api-openapi.yml
- filename: tryrook-io-user-profile-api-openapi.yml
  format: yaml
  label: ROOK User Profile API
  slug: tryrook-io-user-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrook-io/openapi/tryrook-io-user-profile-api-openapi.yml
- filename: tryrook-io-webhooks-api-openapi.yml
  format: yaml
  label: ROOK Webhooks API
  slug: tryrook-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrook-io/openapi/tryrook-io-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: may not use any type of “deep link” (deep-link), “data extraction” (page-scrap), “robot”, “spider” (spider) or other automatic devices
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
    llms_txt_url: https://tryrook.io/llms.txt
    x-probed: https://www.tryrook.io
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
name: ROOK
provenance_date: '2026-11-10'
provider_name: ROOK
provider_slug: tryrook-io
slug: tryrook-io-ai-preferences
source_date: '2026-11-10'
source_filename: tryrook-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tryrook.io/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ROOK\naid: tryrook-io\nurl: https://tryrook.io/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: may not use any type of “deep link” (deep-link), “data extraction” (page-scrap), “robot”, “spider” (spider)\n    or other automatic devices\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://tryrook.io/llms.txt\n\
  \  x-probed: https://www.tryrook.io\n"
source_yaml_url: https://artifacts.apis.io/tryrook-io/ai-preferences/tryrook-io-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ROOK's own page on 2026-11-10.
synthetic: false
tags:
- Health
- Data Integration
- Wearables
- Healthcare
---
