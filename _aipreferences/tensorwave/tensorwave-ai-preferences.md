---
api_specs:
- filename: tensorwave-generate-api-openapi.yml
  format: yaml
  label: TensorWave Generate API
  slug: tensorwave-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorwave/openapi/tensorwave-generate-api-openapi.yml
- filename: tensorwave-health-api-openapi.yml
  format: yaml
  label: TensorWave Health API
  slug: tensorwave-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorwave/openapi/tensorwave-health-api-openapi.yml
- filename: tensorwave-openai-api-openapi.yml
  format: yaml
  label: TensorWave Open AI API
  slug: tensorwave-openai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorwave/openapi/tensorwave-openai-api-openapi.yml
- filename: tensorwave-slurm-api-openapi.yml
  format: yaml
  label: TensorWave Slurm API
  slug: tensorwave-slurm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorwave/openapi/tensorwave-slurm-api-openapi.yml
- filename: tensorwave-training-api-openapi.yml
  format: yaml
  label: TensorWave Training API
  slug: tensorwave-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tensorwave/openapi/tensorwave-training-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to generate automated searches, requests, or queries to the Site.
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Site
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
    x-probed: https://tensorwave.com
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
name: TensorWave
provenance_date: '2026-11-10'
provider_name: TensorWave
provider_slug: tensorwave
slug: tensorwave-ai-preferences
source_date: '2026-11-10'
source_filename: tensorwave-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tensorwave.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TensorWave\naid: tensorwave\nurl: https://tensorwave.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Site\nagent_actions:\n  stance: prohibited\n  text: to generate automated searches, requests, or queries to the Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://tensorwave.com\n"
source_yaml_url: https://artifacts.apis.io/tensorwave/ai-preferences/tensorwave-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from TensorWave's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Cloud Computing
- GPU
- Infrastructure
- Inference
- Model Training
- High Performance Computing
- Data Center
---
