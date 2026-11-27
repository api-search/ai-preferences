---
api_specs:
- filename: mocki-openapi-generated.yml
  format: yaml
  label: Mocki API
  slug: mocki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mocki/openapi/_ae-authored/mocki-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://mocki.io
  train_ai:
    stance: prohibited
    text: make the Service or Software available to others in a service bureau arrangement or for any similar commercial time-sharing or third party training use
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mocki
provenance_date: '2026-11-10'
provider_name: Mocki
provider_slug: mocki
slug: mocki-ai-preferences
source_date: '2026-11-10'
source_filename: mocki-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mocki.io/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mocki\naid: mocki\nurl: https://mocki.io/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: make the Service or Software available to others in a service bureau arrangement or for any similar commercial\n    time-sharing or third party training use\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n\
  \  x-probed: https://mocki.io\n"
source_yaml_url: https://artifacts.apis.io/mocki/ai-preferences/mocki-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Mocki's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Software-as-a-Service
- Mock API
- Testing
- Development
---
