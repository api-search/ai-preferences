---
api_specs:
- filename: pruna-ai-content-delivery-api-openapi.yml
  format: yaml
  label: Pruna AI Content Delivery API
  slug: pruna-ai-content-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pruna-ai/openapi/pruna-ai-content-delivery-api-openapi.yml
- filename: pruna-ai-file-management-api-openapi.yml
  format: yaml
  label: Pruna AI File Management API
  slug: pruna-ai-file-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pruna-ai/openapi/pruna-ai-file-management-api-openapi.yml
- filename: pruna-ai-predictions-api-openapi.yml
  format: yaml
  label: Pruna AI Predictions API
  slug: pruna-ai-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pruna-ai/openapi/pruna-ai-predictions-api-openapi.yml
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
    llms_txt_url: https://www.pruna.ai/llms.txt
    x-probed: https://www.pruna.ai
  train_ai:
    stance: conditional
    text: use these Models, their Outputs, or their results to train or otherwise improve any other artificial intelligence model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Pruna AI
provenance_date: '2026-11-10'
provider_name: Pruna AI
provider_slug: pruna-ai
slug: pruna-ai-ai-preferences
source_date: '2026-11-10'
source_filename: pruna-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.api.pruna.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pruna AI\naid: pruna-ai\nurl: https://docs.api.pruna.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use these Models, their Outputs, or their results to train or otherwise improve any other artificial intelligence\n    model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.pruna.ai/llms.txt\n\
  \  x-probed: https://www.pruna.ai\n"
source_yaml_url: https://artifacts.apis.io/pruna-ai/ai-preferences/pruna-ai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Pruna AI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Image Generation
- Video Generation
- Generative AI
- Model Optimization
- Inference
- Developer Tools
---
