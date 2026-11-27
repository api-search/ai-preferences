---
api_specs:
- filename: float16-chat-api-openapi.yml
  format: yaml
  label: Float16 Chat API
  slug: float16-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/float16/openapi/float16-chat-api-openapi.yml
- filename: float16-fact-api-openapi.yml
  format: yaml
  label: Float16 Fact API
  slug: float16-fact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/float16/openapi/float16-fact-api-openapi.yml
- filename: float16-float16-api-api-openapi.yml
  format: yaml
  label: Float16 Float16 API
  slug: float16-float16-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/float16/openapi/float16-float16-api-api-openapi.yml
- filename: float16-ocr-api-openapi.yml
  format: yaml
  label: Float16 Ocr API
  slug: float16-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/float16/openapi/float16-ocr-api-openapi.yml
- filename: float16-task-api-openapi.yml
  format: yaml
  label: Float16 Task API
  slug: float16-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/float16/openapi/float16-task-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated access must be pre-approved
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
    x-probed: https://float16.cloud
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
name: Float16
provenance_date: '2026-11-09'
provider_name: Float16
provider_slug: float16
slug: float16-ai-preferences
source_date: '2026-11-09'
source_filename: float16-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.float16.cloud/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Float16\naid: float16\nurl: https://docs.float16.cloud/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Automated access must be pre-approved\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://float16.cloud\n"
source_yaml_url: https://artifacts.apis.io/float16/ai-preferences/float16-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Float16's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cloud
- High Performance Computing
- Artificial Intelligence
---
