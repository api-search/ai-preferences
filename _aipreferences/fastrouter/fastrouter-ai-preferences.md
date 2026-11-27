---
api_specs:
- filename: fastrouter-audio-api-openapi.yml
  format: yaml
  label: Fastrouter Audio API
  slug: fastrouter-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-audio-api-openapi.yml
- filename: fastrouter-batches-api-openapi.yml
  format: yaml
  label: Fastrouter Batches API
  slug: fastrouter-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-batches-api-openapi.yml
- filename: fastrouter-embeddings-api-openapi.yml
  format: yaml
  label: Fastrouter Embeddings API
  slug: fastrouter-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-embeddings-api-openapi.yml
- filename: fastrouter-files-api-openapi.yml
  format: yaml
  label: Fastrouter Files API
  slug: fastrouter-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-files-api-openapi.yml
- filename: fastrouter-generation-api-openapi.yml
  format: yaml
  label: Fastrouter Generation API
  slug: fastrouter-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-generation-api-openapi.yml
- filename: fastrouter-getasyncresponse-api-openapi.yml
  format: yaml
  label: Fastrouter Get Async Response API
  slug: fastrouter-getasyncresponse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-getasyncresponse-api-openapi.yml
- filename: fastrouter-getprompttoaudioresponse-api-openapi.yml
  format: yaml
  label: Fastrouter Get Prompt To Audio Response API
  slug: fastrouter-getprompttoaudioresponse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-getprompttoaudioresponse-api-openapi.yml
- filename: fastrouter-images-api-openapi.yml
  format: yaml
  label: Fastrouter Images API
  slug: fastrouter-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-images-api-openapi.yml
- filename: fastrouter-model-api-openapi.yml
  format: yaml
  label: Fastrouter Model API
  slug: fastrouter-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-model-api-openapi.yml
- filename: fastrouter-models-api-openapi.yml
  format: yaml
  label: Fastrouter Models API
  slug: fastrouter-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-models-api-openapi.yml
- filename: fastrouter-moderations-api-openapi.yml
  format: yaml
  label: Fastrouter Moderations API
  slug: fastrouter-moderations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-moderations-api-openapi.yml
- filename: fastrouter-responses-api-openapi.yml
  format: yaml
  label: Fastrouter Responses API
  slug: fastrouter-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-responses-api-openapi.yml
- filename: fastrouter-videos-api-openapi.yml
  format: yaml
  label: Fastrouter Videos API
  slug: fastrouter-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-videos-api-openapi.yml
- filename: fastrouter-chat-completions-api-openapi.yml
  format: yaml
  label: Fastrouter Chat Completions API
  slug: fastrouter-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastrouter/openapi/fastrouter-chat-completions-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: (iv) transmit, launch or use any automated systems, AI, robots, spiders, crawlers or the like that may access the Site or Site Content in violation of the Terms or disrupt the Site functioning in anyway.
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
    llms_txt_url: https://fastrouter.ai/llms.txt
    x-probed: https://fastrouter.ai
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
name: Fastrouter
provenance_date: '2026-11-09'
provider_name: Fastrouter
provider_slug: fastrouter
slug: fastrouter-ai-preferences
source_date: '2026-11-09'
source_filename: fastrouter-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fastrouter.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fastrouter\naid: fastrouter\nurl: https://fastrouter.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: (iv) transmit, launch or use any automated systems, AI, robots, spiders, crawlers or the like that may access\n    the Site or Site Content in violation of the Terms or disrupt the Site functioning in anyway.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://fastrouter.ai/llms.txt\n  x-probed: https://fastrouter.ai\n"
source_yaml_url: https://artifacts.apis.io/fastrouter/ai-preferences/fastrouter-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Fastrouter's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- API Gateway
- LLM
- Enterprise
---
