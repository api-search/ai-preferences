---
api_specs:
- filename: imgapi-ai-openapi-generated.yml
  format: yaml
  label: ImgAPI API
  slug: imgapi-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/imgapi-ai/openapi/_ae-authored/imgapi-ai-openapi-generated.yml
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
    content_signals: true
    llms_txt_url: null
    x-probed: https://imgapi.ai
  train_ai:
    stance: prohibited
    text: We do not use your content to train our own models or publish your private generations as examples without separate permission.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ImgAPI
provenance_date: '2026-11-09'
provider_name: ImgAPI
provider_slug: imgapi-ai
slug: imgapi-ai-ai-preferences
source_date: '2026-11-09'
source_filename: imgapi-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://imgapi.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ImgAPI\naid: imgapi-ai\nurl: https://imgapi.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your content to train our own models or publish your private generations as examples without\n    separate permission.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://imgapi.ai\n"
source_yaml_url: https://artifacts.apis.io/imgapi-ai/ai-preferences/imgapi-ai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from ImgAPI's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Image Generation
- Image to Image
- Model Comparison
---
