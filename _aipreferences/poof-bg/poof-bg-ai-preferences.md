---
api_specs:
- filename: poof-bg-account-api-openapi.yml
  format: yaml
  label: poof-bg Account API
  slug: poof-bg-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poof-bg/openapi/poof-bg-account-api-openapi.yml
- filename: poof-bg-background-removal-api-openapi.yml
  format: yaml
  label: poof-bg Background Removal API
  slug: poof-bg-background-removal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poof-bg/openapi/poof-bg-background-removal-api-openapi.yml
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
    llms_txt_url: https://poof.bg/llms.txt
    x-probed: https://poof.bg
  train_ai:
    stance: prohibited
    text: We do not retain or use your images for model training.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: poof-bg
provenance_date: '2026-11-10'
provider_name: poof-bg
provider_slug: poof-bg
slug: poof-bg-ai-preferences
source_date: '2026-11-10'
source_filename: poof-bg-ai-preferences.yml
source_heading: AI Preferences
source_page: https://poof.bg/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: poof-bg\naid: poof-bg\nurl: https://poof.bg/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not retain or use your images for model training.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://poof.bg/llms.txt\n  x-probed: https://poof.bg\n"
source_yaml_url: https://artifacts.apis.io/poof-bg/ai-preferences/poof-bg-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from poof-bg's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Background Removal
- Image Processing
- Video Processing
---
