---
api_specs:
- filename: rightnow-audio-api-openapi.yml
  format: yaml
  label: RightNow AI Audio API
  slug: rightnow-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightnow/openapi/rightnow-audio-api-openapi.yml
- filename: rightnow-embeddings-api-openapi.yml
  format: yaml
  label: RightNow AI Embeddings API
  slug: rightnow-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightnow/openapi/rightnow-embeddings-api-openapi.yml
- filename: rightnow-images-api-openapi.yml
  format: yaml
  label: RightNow AI Images API
  slug: rightnow-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightnow/openapi/rightnow-images-api-openapi.yml
- filename: rightnow-models-api-openapi.yml
  format: yaml
  label: RightNow AI Models API
  slug: rightnow-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightnow/openapi/rightnow-models-api-openapi.yml
- filename: rightnow-rerank-api-openapi.yml
  format: yaml
  label: RightNow AI Rerank API
  slug: rightnow-rerank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightnow/openapi/rightnow-rerank-api-openapi.yml
- filename: rightnow-responses-api-openapi.yml
  format: yaml
  label: RightNow AI Responses API
  slug: rightnow-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightnow/openapi/rightnow-responses-api-openapi.yml
- filename: rightnow-chat-completions-api-openapi.yml
  format: yaml
  label: RightNow AI Chat Completions API
  slug: rightnow-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightnow/openapi/rightnow-chat-completions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not access the Services through automated or non-human means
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
    ai_txt_url: https://runinfra.ai/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://runinfra.ai/llms.txt
    x-probed: https://www.runinfra.ai
  train_ai:
    stance: prohibited
    text: We represent and warrant that we do not train any AI or machine-learning model using your inputs, your outputs, or your pipeline configurations.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: RightNow AI
provenance_date: '2026-11-10'
provider_name: RightNow AI
provider_slug: rightnow
slug: rightnow-ai-preferences
source_date: '2026-11-10'
source_filename: rightnow-ai-preferences.yml
source_heading: AI Preferences
source_page: https://runinfra.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RightNow AI\naid: rightnow\nurl: https://runinfra.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We represent and warrant that we do not train any AI or machine-learning model using your inputs, your outputs,\n    or your pipeline configurations.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not access the Services through automated or non-human means\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://runinfra.ai/ai.txt\n  llms_txt_url: https://runinfra.ai/llms.txt\n  x-probed: https://www.runinfra.ai\n"
source_yaml_url: https://artifacts.apis.io/rightnow/ai-preferences/rightnow-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from RightNow AI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Inference
- GPU
- Model Deployment
- Serverless
- OpenAI-Compatible
- Embeddings
- MLOps
---
