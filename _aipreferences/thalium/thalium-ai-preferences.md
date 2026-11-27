---
api_specs:
- filename: thalium-openapi-generated.yml
  format: yaml
  label: SYSGRAFT API
  slug: thalium-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thalium/openapi/_ae-authored/thalium-openapi-generated.yml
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
    x-probed: https://thalium.io
  train_ai:
    stance: conditional
    text: Thalium will not use your data to train general-purpose AI models without your explicit consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SYSGRAFT
provenance_date: '2026-11-10'
provider_name: SYSGRAFT
provider_slug: thalium
slug: thalium-ai-preferences
source_date: '2026-11-10'
source_filename: thalium-ai-preferences.yml
source_heading: AI Preferences
source_page: https://thalium.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SYSGRAFT\naid: thalium\nurl: https://thalium.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Thalium will not use your data to train general-purpose AI models without your explicit consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://thalium.io\n"
source_yaml_url: https://artifacts.apis.io/thalium/ai-preferences/thalium-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from SYSGRAFT's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Privacy
- Memory API
- Orchestration
---
