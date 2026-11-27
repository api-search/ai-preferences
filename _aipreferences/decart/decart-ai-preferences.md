---
api_specs:
- filename: decart-client-api-openapi.yml
  format: yaml
  label: Decart Client API
  slug: decart-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-client-api-openapi.yml
- filename: decart-files-api-openapi.yml
  format: yaml
  label: Decart Files API
  slug: decart-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-files-api-openapi.yml
- filename: decart-generate-api-openapi.yml
  format: yaml
  label: Decart Generate API
  slug: decart-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-generate-api-openapi.yml
- filename: decart-jobs-api-openapi.yml
  format: yaml
  label: Decart Jobs API
  slug: decart-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-jobs-api-openapi.yml
- filename: decart-models-api-openapi.yml
  format: yaml
  label: Decart Models API
  slug: decart-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-models-api-openapi.yml
- filename: decart-realtime-api-openapi.yml
  format: yaml
  label: Decart Realtime API
  slug: decart-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decart/openapi/decart-realtime-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (iv) use or launch any automated system (including without limitation, “robots” and “spiders”) to access the Platform;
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
    llms_txt_url: https://decart.ai/llms.txt
    x-probed: https://decart.ai
  train_ai:
    stance: conditional
    text: Decart.ai may use Content to develop, improve (including to train our AI models), provide and maintain the Platform and in furthering its business
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Decart
provenance_date: '2026-11-09'
provider_name: Decart
provider_slug: decart
slug: decart-ai-preferences
source_date: '2026-11-09'
source_filename: decart-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.platform.decart.ai/resources/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Decart\naid: decart\nurl: https://docs.platform.decart.ai/resources/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Decart.ai may use Content to develop, improve (including to train our AI models), provide and maintain the\n    Platform and in furthering its business\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (iv) use or launch any automated system (including without limitation, “robots” and “spiders”) to access\n    the Platform;\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://decart.ai/llms.txt\n  x-probed: https://decart.ai\n"
source_yaml_url: https://artifacts.apis.io/decart/ai-preferences/decart-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Decart's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Machine Learning
- Video
- Video Generation
- Video Editing
- Image Editing
- Real-Time
- Generative AI
- World Models
- Streaming
- WebRTC
- Media
- Developer Tools
- Company
- A2A
---
