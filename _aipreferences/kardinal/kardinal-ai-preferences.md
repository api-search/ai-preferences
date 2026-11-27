---
api_specs:
- filename: kardinal-plan-api-openapi.yml
  format: yaml
  label: Kardinal Plan API
  slug: kardinal-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kardinal/openapi/kardinal-plan-api-openapi.yml
- filename: kardinal-solution-api-openapi.yml
  format: yaml
  label: Kardinal Solution API
  slug: kardinal-solution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kardinal/openapi/kardinal-solution-api-openapi.yml
- filename: kardinal-webhook-api-openapi.yml
  format: yaml
  label: Kardinal Webhook API
  slug: kardinal-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kardinal/openapi/kardinal-webhook-api-openapi.yml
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
    stance: allowed
    text: The photo/video address recognition (OCR) and voice input features rely on third-party artificial intelligence services (Google Gemini via Vertex AI).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://kardinal.ai/llms.txt
    x-probed: https://kardinal.ai
  train_ai:
    stance: prohibited
    text: this content is transmitted to the provider solely for recognition purposes, under the conditions described in the Privacy Policy (§ 4.1), without being used to train models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Kardinal
provenance_date: '2026-11-09'
provider_name: Kardinal
provider_slug: kardinal
slug: kardinal-ai-preferences
source_date: '2026-11-09'
source_filename: kardinal-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kardinal.ai/terms-of-service-laskar/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kardinal\naid: kardinal\nurl: https://kardinal.ai/terms-of-service-laskar/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: this content is transmitted to the provider solely for recognition purposes, under the conditions described\n    in the Privacy Policy (§ 4.1), without being used to train models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The photo/video address recognition (OCR) and voice input features rely on third-party artificial intelligence\n    services (Google Gemini via Vertex AI).\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://kardinal.ai/llms.txt\n  x-probed: https://kardinal.ai\n"
source_yaml_url: https://artifacts.apis.io/kardinal/ai-preferences/kardinal-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Kardinal's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Software-as-a-Service
- Route Optimization
- Vehicle Routing
- Last Mile Delivery
- Logistics
- Supply Chain
- Transportation
- Fleet Management
- Optimization
- A2A
---
