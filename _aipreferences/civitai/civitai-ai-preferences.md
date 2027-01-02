---
api_specs:
- filename: civitai-blobs-api-openapi.yml
  format: yaml
  label: Civitai Blobs API
  slug: civitai-blobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civitai/openapi/civitai-blobs-api-openapi.yml
- filename: civitai-creators-api-openapi.yml
  format: yaml
  label: Civitai Creators API
  slug: civitai-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civitai/openapi/civitai-creators-api-openapi.yml
- filename: civitai-enums-api-openapi.yml
  format: yaml
  label: Civitai Enums API
  slug: civitai-enums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civitai/openapi/civitai-enums-api-openapi.yml
- filename: civitai-images-api-openapi.yml
  format: yaml
  label: Civitai Images API
  slug: civitai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civitai/openapi/civitai-images-api-openapi.yml
- filename: civitai-models-api-openapi.yml
  format: yaml
  label: Civitai Models API
  slug: civitai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civitai/openapi/civitai-models-api-openapi.yml
- filename: civitai-permissions-api-openapi.yml
  format: yaml
  label: Civitai Permissions API
  slug: civitai-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civitai/openapi/civitai-permissions-api-openapi.yml
- filename: civitai-tags-api-openapi.yml
  format: yaml
  label: Civitai Tags API
  slug: civitai-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civitai/openapi/civitai-tags-api-openapi.yml
- filename: civitai-users-api-openapi.yml
  format: yaml
  label: Civitai Users API
  slug: civitai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civitai/openapi/civitai-users-api-openapi.yml
- filename: civitai-vault-api-openapi.yml
  format: yaml
  label: Civitai Vault API
  slug: civitai-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civitai/openapi/civitai-vault-api-openapi.yml
- filename: civitai-workflows-api-openapi.yml
  format: yaml
  label: Civitai Workflows API
  slug: civitai-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civitai/openapi/civitai-workflows-api-openapi.yml
- filename: civitai-recipes-api-openapi.yml
  format: yaml
  label: Civitai Recipes API
  slug: civitai-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civitai/openapi/civitai-recipes-api-openapi.yml
- filename: civitai-model-versions-api-openapi.yml
  format: yaml
  label: Civitai Model Versions API
  slug: civitai-model-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/civitai/openapi/civitai-model-versions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: access, search, or otherwise use any portion of the Service through the use of any engine, software, tool, agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools)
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
    x-probed: https://www.civitai.com
  train_ai:
    stance: conditional
    text: you will not use an LTX-Derived Model or any output of one to train, improve, or fine-tune any other machine learning model or artificial intelligence system for commercial purposes
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Civitai
provenance_date: '2026-11-09'
provider_name: Civitai
provider_slug: civitai
slug: civitai-ai-preferences
source_date: '2026-11-09'
source_filename: civitai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://civitai.com/content/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Civitai\naid: civitai\nurl: https://civitai.com/content/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: you will not use an LTX-Derived Model or any output of one to train, improve, or fine-tune any other machine\n    learning model or artificial intelligence system for commercial purposes\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: access, search, or otherwise use any portion of the Service through the use of any engine,\
  \ software, tool,\n    agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.civitai.com\n"
source_yaml_url: https://artifacts.apis.io/civitai/ai-preferences/civitai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Civitai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Image Generation
- Video Generation
- Stable Diffusion
- SDXL
- Flux
- LoRA
- Model Hosting
- Community
- Generative AI
---
