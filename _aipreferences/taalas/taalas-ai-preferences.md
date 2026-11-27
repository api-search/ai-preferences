---
api_specs:
- filename: taalas-inference-api-openapi.yml
  format: yaml
  label: Taalas API
  slug: taalas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taalas/openapi/taalas-inference-api-openapi.yml
- filename: taalas-models-api-openapi.yml
  format: yaml
  label: Taalas Models API
  slug: taalas-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taalas/openapi/taalas-models-api-openapi.yml
- filename: taalas-monitoring-api-openapi.yml
  format: yaml
  label: Taalas Monitoring API
  slug: taalas-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taalas/openapi/taalas-monitoring-api-openapi.yml
claim_count: 2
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
    llms_txt_url: null
    x-probed: https://taalas.com
  train_ai:
    stance: prohibited
    text: Taalas does not use the Prompts and Outputs for any purpose, including to create, train, fine tune, or otherwise improve an AI model.
  train_genai:
    stance: prohibited
    text: Taalas does not use the Prompts and Outputs for any purpose, including to create, train, fine tune, or otherwise improve an AI model.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Taalas
provenance_date: '2026-11-10'
provider_name: Taalas
provider_slug: taalas
slug: taalas-ai-preferences
source_date: '2026-11-10'
source_filename: taalas-ai-preferences.yml
source_heading: AI Preferences
source_page: https://taalas.com/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Taalas\naid: taalas\nurl: https://taalas.com/terms-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Taalas does not use the Prompts and Outputs for any purpose, including to create, train, fine tune, or otherwise\n    improve an AI model.\ntrain_genai:\n  stance: prohibited\n  text: Taalas does not use the Prompts and Outputs for any purpose, including to create, train, fine tune, or otherwise\n    improve an AI model.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://taalas.com\n"
source_yaml_url: https://artifacts.apis.io/taalas/ai-preferences/taalas-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Taalas's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Inference
- Semiconductors
- AI Accelerators
- LLM
- Llama
- OpenAI-Compatible
- Hardware
- Deep Tech
---
