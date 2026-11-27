---
api_specs:
- filename: fal-ai-asyncapi.yml
  format: yaml
  label: fal Realtime API
  slug: fal-realtime-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/fal-ai/asyncapi/fal-ai-asyncapi.yml
- filename: fal-ai-asyncapi.yml
  format: yaml
  label: fal Streaming API
  slug: fal-streaming-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/fal-ai/asyncapi/fal-ai-asyncapi.yml
- filename: fal-ai-apps-api-openapi.yml
  format: yaml
  label: fal Apps API
  slug: fal-ai-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fal-ai/openapi/fal-ai-apps-api-openapi.yml
- filename: fal-ai-files-api-openapi.yml
  format: yaml
  label: fal Files API
  slug: fal-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fal-ai/openapi/fal-ai-files-api-openapi.yml
- filename: fal-ai-queue-api-openapi.yml
  format: yaml
  label: fal Queue API
  slug: fal-ai-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fal-ai/openapi/fal-ai-queue-api-openapi.yml
- filename: fal-ai-secrets-api-openapi.yml
  format: yaml
  label: fal Secrets API
  slug: fal-ai-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fal-ai/openapi/fal-ai-secrets-api-openapi.yml
- filename: fal-ai-storage-api-openapi.yml
  format: yaml
  label: fal Storage API
  slug: fal-ai-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fal-ai/openapi/fal-ai-storage-api-openapi.yml
- filename: fal-ai-streaming-api-openapi.yml
  format: yaml
  label: fal Streaming API
  slug: fal-ai-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fal-ai/openapi/fal-ai-streaming-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (vii) use any data mining, robots, or data gathering or extraction methods
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services provide AI content generation features that allows the creation of Output Content
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://fal.ai/llms.txt
    x-probed: https://www.fal.ai
  train_ai:
    stance: conditional
    text: Company may generate, collect, store, use, transfer, and/or disclose to third parties Usage Data and use Usage Data to perform data analytics; to monitor, improve, and support the Services; to design, develop, and offer Company products, services, and AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: fal
provenance_date: '2026-11-09'
provider_name: fal
provider_slug: fal-ai
slug: fal-ai-ai-preferences
source_date: '2026-11-09'
source_filename: fal-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fal.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: fal\naid: fal-ai\nurl: https://fal.ai/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Company may generate, collect, store, use, transfer, and/or disclose to third parties Usage Data and use\n    Usage Data to perform data analytics; to monitor, improve, and support the Services; to design, develop, and\n    offer Company products, services, and AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services provide AI content generation features that allows the creation of Output Content\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (vii) use any data mining, robots, or data gathering or extraction methods\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://fal.ai/llms.txt\n  x-probed: https://www.fal.ai\n"
source_yaml_url: https://artifacts.apis.io/fal-ai/ai-preferences/fal-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from fal's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Generative AI
- Generative Media
- Image Generation
- Video Generation
- Audio Generation
- Inference
- Serverless
- GPU
- MCP
- Real-Time
---
