---
api_specs:
- filename: sprite-ai-openapi-generated.yml
  format: yaml
  label: Sprite AI API
  slug: sprite-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprite-ai/openapi/_ae-authored/sprite-ai-openapi-generated.yml
- filename: sprite-ai-cancel-api-openapi.yml
  format: yaml
  label: Sprite AI Cancel API
  slug: sprite-ai-cancel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprite-ai/openapi/sprite-ai-cancel-api-openapi.yml
- filename: sprite-ai-palettes-api-openapi.yml
  format: yaml
  label: Sprite AI Palettes API
  slug: sprite-ai-palettes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprite-ai/openapi/sprite-ai-palettes-api-openapi.yml
- filename: sprite-ai-sprite-ai-api-api-openapi.yml
  format: yaml
  label: Sprite AI Sprite AI API
  slug: sprite-ai-sprite-ai-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprite-ai/openapi/sprite-ai-sprite-ai-api-api-openapi.yml
- filename: sprite-ai-sprites-api-openapi.yml
  format: yaml
  label: Sprite AI Sprites API
  slug: sprite-ai-sprites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sprite-ai/openapi/sprite-ai-sprites-api-openapi.yml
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
    llms_txt_url: https://www.sprite-ai.art/llms.txt
    x-probed: https://www.sprite-ai.art
  train_ai:
    stance: conditional
    text: When that is on, we never use your sprites, uploads or prompts to train AI models, your public sprites included.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sprite AI
provenance_date: '2026-11-10'
provider_name: Sprite AI
provider_slug: sprite-ai
slug: sprite-ai-ai-preferences
source_date: '2026-11-10'
source_filename: sprite-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sprite-ai.art/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sprite AI\naid: sprite-ai\nurl: https://www.sprite-ai.art/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: When that is on, we never use your sprites, uploads or prompts to train AI models, your public sprites included.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.sprite-ai.art/llms.txt\n\
  \  x-probed: https://www.sprite-ai.art\n"
source_yaml_url: https://artifacts.apis.io/sprite-ai/ai-preferences/sprite-ai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Sprite AI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Gaming
- Graphics
- REST API
---
