---
api_specs:
- filename: modal-labs-modal-web-endpoints-representative-api-openapi.yml
  format: yaml
  label: Modal Web Endpoints (Representative) API
  slug: modal-labs-modal-web-endpoints-representative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/modal-labs/openapi/modal-labs-modal-web-endpoints-representative-api-openapi.yml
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
    llms_txt_url: https://modal.com/llms.txt
    x-probed: https://modal.com
  train_ai:
    stance: prohibited
    text: 'Modal will not, except with Customer''s prior written consent: (i) train any AI model using Customer Data'
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Modal
provenance_date: '2026-11-10'
provider_name: Modal
provider_slug: modal-labs
slug: modal-labs-ai-preferences
source_date: '2026-11-10'
source_filename: modal-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://modal.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Modal\naid: modal-labs\nurl: https://modal.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 'Modal will not, except with Customer''s prior written consent: (i) train any AI model using Customer Data'\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://modal.com/llms.txt\n  x-probed:\
  \ https://modal.com\n"
source_yaml_url: https://artifacts.apis.io/modal-labs/ai-preferences/modal-labs-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Modal's own page on 2026-11-10.
synthetic: false
tags:
- Serverless
- Compute
- GPU
- AI Infrastructure
- Sandbox
- Infrastructure as Code
---
