---
api_specs:
- filename: nvidia-nim-completions-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Completions API
  slug: nvidia-nim-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-completions-api-openapi.yml
- filename: nvidia-nim-embeddings-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Embeddings API
  slug: nvidia-nim-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-embeddings-api-openapi.yml
- filename: nvidia-nim-reranking-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Reranking API
  slug: nvidia-nim-reranking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-reranking-api-openapi.yml
- filename: nvidia-nim-models-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Models API
  slug: nvidia-nim-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-models-api-openapi.yml
- filename: nvidia-nim-health-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Health API
  slug: nvidia-nim-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-health-api-openapi.yml
- filename: nvidia-nim-biology-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Biology (BioNeMo) API
  slug: nvidia-nim-biology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-biology-api-openapi.yml
- filename: nvidia-nim-asr-api-openapi.yml
  format: yaml
  label: NVIDIA NIM ASR API
  slug: nvidia-nim-asr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-asr-api-openapi.yml
- filename: nvidia-nim-images-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Images API
  slug: nvidia-nim-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-images-api-openapi.yml
- filename: nvidia-nim-tts-api-openapi.yml
  format: yaml
  label: NVIDIA NIM TTS API
  slug: nvidia-nim-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-tts-api-openapi.yml
- filename: nvidia-nim-chat-completions-api-openapi.yml
  format: yaml
  label: NVIDIA NIM Chat Completions API
  slug: nvidia-nim-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nvidia-nim/openapi/nvidia-nim-chat-completions-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, crawler, data mining tool, data gathering or extraction tool, or any other automatic device, program, algorithm or methodology, or any similar or equivalent manual process, to access, acquire, copy or monitor any portion of the Site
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
    llms_txt_url: https://www.nvidia.com/llms.txt
    x-probed: https://www.nvidia.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: NVIDIA NIM
provenance_date: '2026-11-10'
provider_name: NVIDIA NIM
provider_slug: nvidia-nim
slug: nvidia-nim-ai-preferences
source_date: '2026-11-10'
source_filename: nvidia-nim-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nvidia.com/en-us/about-nvidia/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: NVIDIA NIM\naid: nvidia-nim\nurl: https://www.nvidia.com/en-us/about-nvidia/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, crawler, data mining tool, data gathering or extraction tool, or any other\n    automatic device, program, algorithm or methodology, or any similar or equivalent manual process, to access,\n    acquire, copy or monitor any portion\
  \ of the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.nvidia.com/llms.txt\n  x-probed: https://www.nvidia.com\n"
source_yaml_url: https://artifacts.apis.io/nvidia-nim/ai-preferences/nvidia-nim-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from NVIDIA NIM's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Inference
- Microservices
- LLM
- Foundation Models
- GPU
- Kubernetes
- NVIDIA
- OpenAI-Compatible
---
