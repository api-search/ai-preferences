---
api_specs:
- filename: llmintel-ai-compare-api-openapi.yml
  format: yaml
  label: llmintel-ai Compare API
  slug: llmintel-ai-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmintel-ai/openapi/llmintel-ai-compare-api-openapi.yml
- filename: llmintel-ai-events-api-openapi.yml
  format: yaml
  label: llmintel-ai Events API
  slug: llmintel-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmintel-ai/openapi/llmintel-ai-events-api-openapi.yml
- filename: llmintel-ai-models-api-openapi.yml
  format: yaml
  label: llmintel-ai Models API
  slug: llmintel-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmintel-ai/openapi/llmintel-ai-models-api-openapi.yml
- filename: llmintel-ai-status-api-openapi.yml
  format: yaml
  label: llmintel-ai Status API
  slug: llmintel-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmintel-ai/openapi/llmintel-ai-status-api-openapi.yml
- filename: llmintel-ai-telemetry-api-openapi.yml
  format: yaml
  label: llmintel-ai Telemetry API
  slug: llmintel-ai-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmintel-ai/openapi/llmintel-ai-telemetry-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated means to access the Service beyond documented API usage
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
    x-probed: https://llmintel.ai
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
name: llmintel-ai
provenance_date: '2026-11-09'
provider_name: llmintel-ai
provider_slug: llmintel-ai
slug: llmintel-ai-ai-preferences
source_date: '2026-11-09'
source_filename: llmintel-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://llmintel.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: llmintel-ai\naid: llmintel-ai\nurl: https://llmintel.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated means to access the Service beyond documented API usage\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://llmintel.ai\n"
source_yaml_url: https://artifacts.apis.io/llmintel-ai/ai-preferences/llmintel-ai-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from llmintel-ai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Cost
- Observability
- Telemetry
- Generative AI
---
