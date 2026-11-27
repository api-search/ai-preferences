---
api_specs:
- filename: 3dpack-ing-packing-api-openapi.yml
  format: yaml
  label: 3dpack-ing Packing API
  slug: 3dpack-ing-packing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dpack-ing/openapi/3dpack-ing-packing-api-openapi.yml
- filename: 3dpack-ing-typed-api-openapi.yml
  format: yaml
  label: 3dpack-ing Typed API
  slug: 3dpack-ing-typed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dpack-ing/openapi/3dpack-ing-typed-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Any attempt to automate interactions with the Service is strictly prohibited and may result in account suspension or termination. This does not apply to our API or to our Claude and ChatGPT connectors, which are made to be called by software.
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
    x-probed: https://3dpack.ing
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
name: 3dpack-ing
provenance_date: '2026-11-09'
provider_name: 3dpack-ing
provider_slug: 3dpack-ing
slug: 3dpack-ing-ai-preferences
source_date: '2026-11-09'
source_filename: 3dpack-ing-ai-preferences.yml
source_heading: AI Preferences
source_page: https://3dpack.ing/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 3dpack-ing\naid: 3dpack-ing\nurl: https://3dpack.ing/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Any attempt to automate interactions with the Service is strictly prohibited and may result in account suspension\n    or termination. This does not apply to our API or to our Claude and ChatGPT connectors, which are made to be\n    called by software.\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://3dpack.ing\n"
source_yaml_url: https://artifacts.apis.io/3dpack-ing/ai-preferences/3dpack-ing-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from 3dpack-ing's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Logistics
- 3D
- Software-as-a-Service
---
