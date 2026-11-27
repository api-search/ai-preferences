---
api_specs:
- filename: leonardo-ai-3d-model-assets-api-openapi.yml
  format: yaml
  label: Leonardo.AI 3D Model Assets API
  slug: leonardo-ai-3d-model-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leonardo-ai/openapi/leonardo-ai-3d-model-assets-api-openapi.yml
- filename: leonardo-ai-blueprints-api-openapi.yml
  format: yaml
  label: Leonardo.AI Blueprints API
  slug: leonardo-ai-blueprints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leonardo-ai/openapi/leonardo-ai-blueprints-api-openapi.yml
- filename: leonardo-ai-dataset-api-openapi.yml
  format: yaml
  label: Leonardo.AI Dataset API
  slug: leonardo-ai-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leonardo-ai/openapi/leonardo-ai-dataset-api-openapi.yml
- filename: leonardo-ai-elements-api-openapi.yml
  format: yaml
  label: Leonardo.AI Elements API
  slug: leonardo-ai-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leonardo-ai/openapi/leonardo-ai-elements-api-openapi.yml
- filename: leonardo-ai-image-api-openapi.yml
  format: yaml
  label: Leonardo.AI Image API
  slug: leonardo-ai-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leonardo-ai/openapi/leonardo-ai-image-api-openapi.yml
- filename: leonardo-ai-init-images-api-openapi.yml
  format: yaml
  label: Leonardo.AI Init Images API
  slug: leonardo-ai-init-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leonardo-ai/openapi/leonardo-ai-init-images-api-openapi.yml
- filename: leonardo-ai-media-api-openapi.yml
  format: yaml
  label: Leonardo.AI Media API
  slug: leonardo-ai-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leonardo-ai/openapi/leonardo-ai-media-api-openapi.yml
- filename: leonardo-ai-models-api-openapi.yml
  format: yaml
  label: Leonardo.AI Models API
  slug: leonardo-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leonardo-ai/openapi/leonardo-ai-models-api-openapi.yml
- filename: leonardo-ai-motion-api-openapi.yml
  format: yaml
  label: Leonardo.AI Motion API
  slug: leonardo-ai-motion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leonardo-ai/openapi/leonardo-ai-motion-api-openapi.yml
- filename: leonardo-ai-pricing-calculator-api-openapi.yml
  format: yaml
  label: Leonardo.AI Pricing Calculator API
  slug: leonardo-ai-pricing-calculator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leonardo-ai/openapi/leonardo-ai-pricing-calculator-api-openapi.yml
- filename: leonardo-ai-prompt-api-openapi.yml
  format: yaml
  label: Leonardo.AI Prompt API
  slug: leonardo-ai-prompt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leonardo-ai/openapi/leonardo-ai-prompt-api-openapi.yml
- filename: leonardo-ai-realtime-canvas-api-openapi.yml
  format: yaml
  label: Leonardo.AI Realtime Canvas API
  slug: leonardo-ai-realtime-canvas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leonardo-ai/openapi/leonardo-ai-realtime-canvas-api-openapi.yml
- filename: leonardo-ai-user-api-openapi.yml
  format: yaml
  label: Leonardo.AI User API
  slug: leonardo-ai-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leonardo-ai/openapi/leonardo-ai-user-api-openapi.yml
- filename: leonardo-ai-variation-api-openapi.yml
  format: yaml
  label: Leonardo.AI Variation API
  slug: leonardo-ai-variation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leonardo-ai/openapi/leonardo-ai-variation-api-openapi.yml
- filename: leonardo-ai-generations-api-openapi.yml
  format: yaml
  label: Leonardo.AI Generations API
  slug: leonardo-ai-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leonardo-ai/openapi/leonardo-ai-generations-api-openapi.yml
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
    llms_txt_url: https://leonardo.ai/llms.txt
    x-probed: https://leonardo.ai
  train_ai:
    stance: conditional
    text: We will not use, retain, analyse, or process your Private Content for any other purpose, including training AI models or developing new products without your express written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Leonardo.AI
provenance_date: '2026-11-09'
provider_name: Leonardo.AI
provider_slug: leonardo-ai
slug: leonardo-ai-ai-preferences
source_date: '2026-11-09'
source_filename: leonardo-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://leonardo.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Leonardo.AI\naid: leonardo-ai\nurl: https://leonardo.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We will not use, retain, analyse, or process your Private Content for any other purpose, including training\n    AI models or developing new products without your express written consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://leonardo.ai/llms.txt\n  x-probed: https://leonardo.ai\n"
source_yaml_url: https://artifacts.apis.io/leonardo-ai/ai-preferences/leonardo-ai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Leonardo.AI's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Image Generation
- Video Generation
- Generative AI
- Creative
- 3D
- Diffusion Models
- Canva
---
