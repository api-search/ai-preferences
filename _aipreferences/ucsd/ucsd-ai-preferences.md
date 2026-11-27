---
api_specs:
- filename: ucsd-completions-api-openapi.yml
  format: yaml
  label: TritonAI Developer API — completions
  slug: tritonai-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucsd/openapi/ucsd-completions-api-openapi.yml
- filename: ucsd-embeddings-api-openapi.yml
  format: yaml
  label: TritonAI Developer API — embeddings
  slug: tritonai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucsd/openapi/ucsd-embeddings-api-openapi.yml
- filename: ucsd-models-api-openapi.yml
  format: yaml
  label: TritonAI Developer API — models
  slug: tritonai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucsd/openapi/ucsd-models-api-openapi.yml
- filename: ucsd-images-api-openapi.yml
  format: yaml
  label: TritonAI Developer API — images
  slug: tritonai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucsd/openapi/ucsd-images-api-openapi.yml
- filename: ucsd-audio-api-openapi.yml
  format: yaml
  label: TritonAI Developer API — audio
  slug: tritonai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucsd/openapi/ucsd-audio-api-openapi.yml
- filename: ucsd-scim-api-openapi.yml
  format: yaml
  label: TritonAI Developer API — SCIM 2.0 provisioning
  slug: tritonai-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucsd/openapi/ucsd-scim-api-openapi.yml
- filename: ucsd-objects-api-openapi.yml
  format: yaml
  label: University of California, San Diego Objects API
  slug: ucsd-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucsd/openapi/ucsd-objects-api-openapi.yml
- filename: ucsd-search-api-openapi.yml
  format: yaml
  label: University of California, San Diego Search API
  slug: ucsd-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucsd/openapi/ucsd-search-api-openapi.yml
- filename: ucsd-chat-completions-api-openapi.yml
  format: yaml
  label: University of California, San Diego Chat Completions API
  slug: ucsd-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ucsd/openapi/ucsd-chat-completions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Agentic services use approved capabilities within a stated scope, with people reviewing consequential results and actions.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: For UC-hosted routes, inference, request context, and responses remain within the UC-managed environment and are not sent to the model provider or any third party, including providers outside the United States.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.ucsd.edu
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
name: University of California, San Diego
provenance_date: '2026-11-10'
provider_name: University of California, San Diego
provider_slug: ucsd
slug: ucsd-ai-preferences
source_date: '2026-11-10'
source_filename: ucsd-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tritonai.ucsd.edu/about/trust-architecture.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: University of California, San Diego\naid: ucsd\nurl: https://tritonai.ucsd.edu/about/trust-architecture.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: For UC-hosted routes, inference, request context, and responses remain within the UC-managed environment\n    and are not sent to the model provider or any third party, including providers outside the United States.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Agentic services use approved\
  \ capabilities within a stated scope, with people reviewing consequential results\n    and actions.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.ucsd.edu\n"
source_yaml_url: https://artifacts.apis.io/ucsd/ai-preferences/ucsd-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from University of California, San Diego's own page on 2026-11-10.
synthetic: false
tags:
- Education
- Higher Education
- University
- Public Research University
- UC System
- United States
- California
- Research
- Research Data
- Digital Collections
- Identity Federation
- API Gateway
- Artificial Intelligence
- Research Computing
---
