---
api_specs:
- filename: understudy-labs-capabilities-api-openapi.yml
  format: yaml
  label: Understudy Labs Capabilities API
  slug: understudy-labs-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/understudy-labs/openapi/understudy-labs-capabilities-api-openapi.yml
- filename: understudy-labs-conversations-api-openapi.yml
  format: yaml
  label: Understudy Labs Conversations API
  slug: understudy-labs-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/understudy-labs/openapi/understudy-labs-conversations-api-openapi.yml
- filename: understudy-labs-downloads-api-openapi.yml
  format: yaml
  label: Understudy Labs Downloads API
  slug: understudy-labs-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/understudy-labs/openapi/understudy-labs-downloads-api-openapi.yml
- filename: understudy-labs-feedback-api-openapi.yml
  format: yaml
  label: Understudy Labs Feedback API
  slug: understudy-labs-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/understudy-labs/openapi/understudy-labs-feedback-api-openapi.yml
- filename: understudy-labs-metrics-api-openapi.yml
  format: yaml
  label: Understudy Labs Metrics API
  slug: understudy-labs-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/understudy-labs/openapi/understudy-labs-metrics-api-openapi.yml
- filename: understudy-labs-models-api-openapi.yml
  format: yaml
  label: Understudy Labs Models API
  slug: understudy-labs-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/understudy-labs/openapi/understudy-labs-models-api-openapi.yml
- filename: understudy-labs-residency-api-openapi.yml
  format: yaml
  label: Understudy Labs Residency API
  slug: understudy-labs-residency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/understudy-labs/openapi/understudy-labs-residency-api-openapi.yml
- filename: understudy-labs-runs-api-openapi.yml
  format: yaml
  label: Understudy Labs Runs API
  slug: understudy-labs-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/understudy-labs/openapi/understudy-labs-runs-api-openapi.yml
- filename: understudy-labs-status-api-openapi.yml
  format: yaml
  label: Understudy Labs Status API
  slug: understudy-labs-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/understudy-labs/openapi/understudy-labs-status-api-openapi.yml
- filename: understudy-labs-supervision-api-openapi.yml
  format: yaml
  label: Understudy Labs Supervision API
  slug: understudy-labs-supervision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/understudy-labs/openapi/understudy-labs-supervision-api-openapi.yml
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
    llms_txt_url: https://understudylabs.com/llms.txt
    x-probed: https://understudylabs.com
  train_ai:
    stance: conditional
    text: We do not use one customer's prompts, outputs, traces, datasets, evals, labels, model artifacts, or other customer payloads to train, fine-tune, evaluate, or improve models for another customer.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Understudy Labs
provenance_date: '2026-11-10'
provider_name: Understudy Labs
provider_slug: understudy-labs
slug: understudy-labs-ai-preferences
source_date: '2026-11-10'
source_filename: understudy-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://understudylabs.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Understudy Labs\naid: understudy-labs\nurl: https://understudylabs.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: We do not use one customer's prompts, outputs, traces, datasets, evals, labels, model artifacts, or other\n    customer payloads to train, fine-tune, evaluate, or improve models for another customer.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://understudylabs.com/llms.txt\n  x-probed: https://understudylabs.com\n"
source_yaml_url: https://artifacts.apis.io/understudy-labs/ai-preferences/understudy-labs-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Understudy Labs's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- LLM Gateway
- Machine Learning
- Open Source
- Model Routing
- Evaluation
- Fine-Tuning
- AI Infrastructure
- Developer Tools
---
