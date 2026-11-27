---
api_specs:
- filename: moondream-openai-compatibility-api-openapi.yml
  format: yaml
  label: Moondream OpenAI Compatibility API
  slug: moondream-openai-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moondream/openapi/moondream-openai-compatibility-api-openapi.yml
- filename: moondream-skills-api-openapi.yml
  format: yaml
  label: Moondream Skills API
  slug: moondream-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moondream/openapi/moondream-skills-api-openapi.yml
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
    x-probed: https://moondream.ai
  train_ai:
    stance: conditional
    text: Use the Service to develop, train, or improve any machine learning models that compete with M87 Labs or any of its products or services, including Moondream, except through the Service's Fine-Tuning Features
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Moondream
provenance_date: '2026-11-10'
provider_name: Moondream
provider_slug: moondream
slug: moondream-ai-preferences
source_date: '2026-11-10'
source_filename: moondream-ai-preferences.yml
source_heading: AI Preferences
source_page: https://moondream.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Moondream\naid: moondream\nurl: https://moondream.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use the Service to develop, train, or improve any machine learning models that compete with M87 Labs or\n    any of its products or services, including Moondream, except through the Service's Fine-Tuning Features\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://moondream.ai\n"
source_yaml_url: https://artifacts.apis.io/moondream/ai-preferences/moondream-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Moondream's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Computer Vision
- Vision Language Model
- Object Detection
- Image Captioning
- OCR
- Developer Tools
---
