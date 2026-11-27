---
api_specs:
- filename: segmind-inference-api-openapi.yml
  format: yaml
  label: Segmind Inference API
  slug: segmind-inference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segmind/openapi/segmind-inference-api-openapi.yml
- filename: segmind-account-api-openapi.yml
  format: yaml
  label: Segmind Account API
  slug: segmind-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segmind/openapi/segmind-account-api-openapi.yml
- filename: segmind-storage-api-openapi.yml
  format: yaml
  label: Segmind Storage API
  slug: segmind-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segmind/openapi/segmind-storage-api-openapi.yml
- filename: segmind-fine-tuning-api-openapi.yml
  format: yaml
  label: Segmind Fine-tuning API
  slug: segmind-fine-tuning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/segmind/openapi/segmind-fine-tuning-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: attempt to access, search, or create accounts for any of our services by any means other than our publicly supported interfaces or as otherwise authorized by us
  agent_onboarding:
    stance: conditional
    text: attempt to access, search, or create accounts for any of our services by any means other than our publicly supported interfaces or as otherwise authorized by us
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
    llms_txt_url: https://www.segmind.com/llms.txt
    x-probed: https://www.segmind.com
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
name: Segmind
provenance_date: '2026-11-10'
provider_name: Segmind
provider_slug: segmind
slug: segmind-ai-preferences
source_date: '2026-11-10'
source_filename: segmind-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.segmind.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Segmind\naid: segmind\nurl: https://www.segmind.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: attempt to access, search, or create accounts for any of our services by any means other than our publicly\n    supported interfaces or as otherwise authorized by us\nagent_actions:\n  stance: conditional\n  text: attempt to access, search, or create accounts for any of our services by any means other than our publicly\n    supported interfaces\
  \ or as otherwise authorized by us\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.segmind.com/llms.txt\n  x-probed: https://www.segmind.com\n"
source_yaml_url: https://artifacts.apis.io/segmind/ai-preferences/segmind-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Segmind's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Machine Learning
- Generative AI
- Inference
- Image Generation
- Video Generation
- Serverless
- GPU
- Workflows
- Fine-Tuning
---
