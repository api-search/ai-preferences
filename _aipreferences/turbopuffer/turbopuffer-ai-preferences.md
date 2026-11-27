---
api_specs:
- filename: turbopuffer-namespaces-api-openapi.yml
  format: yaml
  label: turbopuffer Namespaces API
  slug: turbopuffer-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbopuffer/openapi/turbopuffer-namespaces-api-openapi.yml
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
    llms_txt_url: https://turbopuffer.com/llms.txt
    x-probed: https://turbopuffer.com
  train_ai:
    stance: conditional
    text: turbopuffer will not, without Customer's prior written consent, use any Customer Data to train any artificial intelligence or machine learning models or algorithms that turbopuffer incorporates into the Service provided to other customers.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: turbopuffer
provenance_date: '2026-11-10'
provider_name: turbopuffer
provider_slug: turbopuffer
slug: turbopuffer-ai-preferences
source_date: '2026-11-10'
source_filename: turbopuffer-ai-preferences.yml
source_heading: AI Preferences
source_page: https://turbopuffer.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: turbopuffer\naid: turbopuffer\nurl: https://turbopuffer.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: turbopuffer will not, without Customer's prior written consent, use any Customer Data to train any artificial\n    intelligence or machine learning models or algorithms that turbopuffer incorporates into the Service provided\n    to other customers.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://turbopuffer.com/llms.txt\n  x-probed: https://turbopuffer.com\n"
source_yaml_url: https://artifacts.apis.io/turbopuffer/ai-preferences/turbopuffer-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from turbopuffer's own page on 2026-11-10.
synthetic: false
tags:
- Vector Search
- Full-Text Search
- Hybrid Search
- BM25
- Serverless
- Object Storage
- RAG
- Semantic Search
- AI Infrastructure
- Embeddings
---
