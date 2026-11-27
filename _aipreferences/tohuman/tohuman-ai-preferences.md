---
api_specs:
- filename: tohuman-humanizations-api-openapi.yml
  format: yaml
  label: ToHuman Humanizations API
  slug: tohuman-humanizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tohuman/openapi/tohuman-humanizations-api-openapi.yml
- filename: tohuman-humanize-api-openapi.yml
  format: yaml
  label: ToHuman Humanize API
  slug: tohuman-humanize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tohuman/openapi/tohuman-humanize-api-openapi.yml
- filename: tohuman-submit-api-openapi.yml
  format: yaml
  label: ToHuman Submit API
  slug: tohuman-submit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tohuman/openapi/tohuman-submit-api-openapi.yml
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
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://tohuman.io
  train_ai:
    stance: prohibited
    text: We process your text solely to provide the humanization service and do not use your content to train our models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ToHuman
provenance_date: '2026-11-10'
provider_name: ToHuman
provider_slug: tohuman
slug: tohuman-ai-preferences
source_date: '2026-11-10'
source_filename: tohuman-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tohuman.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ToHuman\naid: tohuman\nurl: https://tohuman.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We process your text solely to provide the humanization service and do not use your content to train our\n    models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://tohuman.io\n"
source_yaml_url: https://artifacts.apis.io/tohuman/ai-preferences/tohuman-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from ToHuman's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Text-Humanization
- Content Generation
- Marketing
- Software-as-a-Service
---
