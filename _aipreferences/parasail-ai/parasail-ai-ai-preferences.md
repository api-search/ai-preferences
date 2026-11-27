---
api_specs:
- filename: parasail-ai-batch-api-openapi.yml
  format: yaml
  label: Parasail Batch API
  slug: parasail-ai-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parasail-ai/openapi/parasail-ai-batch-api-openapi.yml
- filename: parasail-ai-completions-api-openapi.yml
  format: yaml
  label: Parasail Completions API
  slug: parasail-ai-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parasail-ai/openapi/parasail-ai-completions-api-openapi.yml
- filename: parasail-ai-deployments-api-openapi.yml
  format: yaml
  label: Parasail Deployments API
  slug: parasail-ai-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parasail-ai/openapi/parasail-ai-deployments-api-openapi.yml
- filename: parasail-ai-embeddings-api-openapi.yml
  format: yaml
  label: Parasail Embeddings API
  slug: parasail-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parasail-ai/openapi/parasail-ai-embeddings-api-openapi.yml
- filename: parasail-ai-files-api-openapi.yml
  format: yaml
  label: Parasail Files API
  slug: parasail-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parasail-ai/openapi/parasail-ai-files-api-openapi.yml
- filename: parasail-ai-models-api-openapi.yml
  format: yaml
  label: Parasail Models API
  slug: parasail-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parasail-ai/openapi/parasail-ai-models-api-openapi.yml
- filename: parasail-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Parasail Chat Completions API
  slug: parasail-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parasail-ai/openapi/parasail-ai-chat-completions-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, off-line reader, data mining tool, or any other automated means to access the Platform in a manner than sends more request messages to the servers running the Platform than a human can reasonably produce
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
    x-probed: https://www.parasail.io
  train_ai:
    stance: prohibited
    text: We will not use your Content to train our own models or to improve the Platform.
  train_genai:
    stance: prohibited
    text: We will not use your Content to train our own models or to improve the Platform.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Parasail
provenance_date: '2026-11-10'
provider_name: Parasail
provider_slug: parasail-ai
slug: parasail-ai-ai-preferences
source_date: '2026-11-10'
source_filename: parasail-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.parasail.io/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Parasail\naid: parasail-ai\nurl: https://www.parasail.io/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We will not use your Content to train our own models or to improve the Platform.\ntrain_genai:\n  stance: prohibited\n  text: We will not use your Content to train our own models or to improve the Platform.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, off-line reader, data mining tool, or any other automated means to access\n    the\
  \ Platform in a manner than sends more request messages to the servers running the Platform than a human can\n    reasonably produce\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.parasail.io\n"
source_yaml_url: https://artifacts.apis.io/parasail-ai/ai-preferences/parasail-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Parasail's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- GPU
- Inference
- LLM
- Open Source Models
- Hugging Face
- Batch
- Embeddings
- Tokenmaxxing
- Supercloud
---
