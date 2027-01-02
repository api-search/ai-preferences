---
api_specs:
- filename: google-gemini-auth-tokens-api-openapi.yml
  format: yaml
  label: Google Gemini Gemini Auth Tokens API
  slug: google-gemini-auth-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-gemini/openapi/google-gemini-auth-tokens-api-openapi.yml
- filename: google-gemini-batches-api-openapi.yml
  format: yaml
  label: Google Gemini Gemini Batches API
  slug: google-gemini-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-gemini/openapi/google-gemini-batches-api-openapi.yml
- filename: google-gemini-corpora-api-openapi.yml
  format: yaml
  label: Google Gemini Gemini Corpora API
  slug: google-gemini-corpora-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-gemini/openapi/google-gemini-corpora-api-openapi.yml
- filename: google-gemini-dynamic-api-openapi.yml
  format: yaml
  label: Google Gemini Gemini Dynamic API
  slug: google-gemini-dynamic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-gemini/openapi/google-gemini-dynamic-api-openapi.yml
- filename: google-gemini-environments-api-openapi.yml
  format: yaml
  label: Google Gemini Gemini Environments API
  slug: google-gemini-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-gemini/openapi/google-gemini-environments-api-openapi.yml
- filename: google-gemini-files-api-openapi.yml
  format: yaml
  label: Google Gemini Gemini Files API
  slug: google-gemini-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-gemini/openapi/google-gemini-files-api-openapi.yml
- filename: google-gemini-media-api-openapi.yml
  format: yaml
  label: Google Gemini Gemini Media API
  slug: google-gemini-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-gemini/openapi/google-gemini-media-api-openapi.yml
- filename: google-gemini-models-api-openapi.yml
  format: yaml
  label: Google Gemini Gemini Models API
  slug: google-gemini-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-gemini/openapi/google-gemini-models-api-openapi.yml
- filename: google-gemini-cached-contents-api-openapi.yml
  format: yaml
  label: Google Gemini Gemini Cached Contents API
  slug: google-gemini-cached-contents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-gemini/openapi/google-gemini-cached-contents-api-openapi.yml
- filename: google-gemini-file-search-stores-api-openapi.yml
  format: yaml
  label: Google Gemini Gemini File Search Stores API
  slug: google-gemini-file-search-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-gemini/openapi/google-gemini-file-search-stores-api-openapi.yml
- filename: google-gemini-generated-files-api-openapi.yml
  format: yaml
  label: Google Gemini Gemini Generated Files API
  slug: google-gemini-generated-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-gemini/openapi/google-gemini-generated-files-api-openapi.yml
- filename: google-gemini-interactions-api-openapi.yml
  format: yaml
  label: Google Gemini Gemini Interactions API
  slug: google-gemini-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-gemini/openapi/google-gemini-interactions-api-openapi.yml
- filename: google-gemini-tuned-models-api-openapi.yml
  format: yaml
  label: Google Gemini Gemini Tuned Models API
  slug: google-gemini-tuned-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-gemini/openapi/google-gemini-tuned-models-api-openapi.yml
- filename: google-gemini-interactions-core-api-openapi.yml
  format: yaml
  label: Google Gemini Gemini Interactions Core API
  slug: google-gemini-interactions-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-gemini/openapi/google-gemini-interactions-core-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You will not automatically bypass any requests for human confirmation.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://google.dev
  train_ai:
    stance: prohibited
    text: You will not, and will not allow your end user or any third party to, cache, frame, syndicate, resell, analyze, train on, or otherwise learn from Grounded Results or Search Suggestions.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Google Gemini
provenance_date: '2026-11-09'
provider_name: Google Gemini
provider_slug: google-gemini
slug: google-gemini-ai-preferences
source_date: '2026-11-09'
source_filename: google-gemini-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aistudio.google.com/docs/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Google Gemini\naid: google-gemini\nurl: https://aistudio.google.com/docs/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You will not, and will not allow your end user or any third party to, cache, frame, syndicate, resell, analyze,\n    train on, or otherwise learn from Grounded Results or Search Suggestions.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You will not automatically bypass any requests for human confirmation.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://google.dev\n"
source_yaml_url: https://artifacts.apis.io/google-gemini/ai-preferences/google-gemini-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Google Gemini's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- Artificial Intelligence
- Code Generation
- Embeddings
- Generative AI
- Image Generation
- LLM
- Machine Learning
- Multi-Modal
- Real-Time
- Foundation Models
- Agents
- Audio Understanding
- Batch Processing
- Deep Research
- Document Understanding
- Function Calling
- Structured Output
- Text-to-Speech
- Video Generation
- Video Understanding
---
