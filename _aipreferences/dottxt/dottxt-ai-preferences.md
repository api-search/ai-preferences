---
api_specs:
- filename: dottxt-models-api-openapi.yml
  format: yaml
  label: dottxt Models API
  slug: dottxt-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-models-api-openapi.yml
- filename: dottxt-batches-api-openapi.yml
  format: yaml
  label: dottxt Batches API
  slug: dottxt-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-batches-api-openapi.yml
- filename: dottxt-embeddings-api-openapi.yml
  format: yaml
  label: dottxt Embeddings API
  slug: dottxt-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-embeddings-api-openapi.yml
- filename: dottxt-files-api-openapi.yml
  format: yaml
  label: dottxt Files API
  slug: dottxt-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-files-api-openapi.yml
- filename: dottxt-responses-api-api-openapi.yml
  format: yaml
  label: dottxt Responses API
  slug: dottxt-responses-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-responses-api-api-openapi.yml
- filename: dottxt-chat-completions-api-openapi.yml
  format: yaml
  label: dottxt Chat Completions API
  slug: dottxt-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dottxt/openapi/dottxt-chat-completions-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated systems (such as bots or scrapers) without prior permission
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
    llms_txt_url: https://dottxt.ai/llms.txt
    x-probed: https://dottxt.ai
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
name: dottxt
provenance_date: '2026-11-09'
provider_name: dottxt
provider_slug: dottxt
slug: dottxt-ai-preferences
source_date: '2026-11-09'
source_filename: dottxt-ai-preferences.yml
source_heading: AI Preferences
source_page: https://dottxt.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: dottxt\naid: dottxt\nurl: https://dottxt.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated systems (such as bots or scrapers) without prior permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://dottxt.ai/llms.txt\n  x-probed: https://dottxt.ai\n"
source_yaml_url: https://artifacts.apis.io/dottxt/ai-preferences/dottxt-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from dottxt's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- LLM
- Structured Outputs
- JSON Schema
- Machine Learning
- Developer Tools
- Constrained Decoding
- Inference
---
