---
api_specs:
- filename: sofy-applications-api-openapi.yml
  format: yaml
  label: SOFY Applications API
  slug: sofy-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sofy/openapi/sofy-applications-api-openapi.yml
- filename: sofy-scheduled-runs-api-openapi.yml
  format: yaml
  label: SOFY Scheduled Runs API
  slug: sofy-scheduled-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sofy/openapi/sofy-scheduled-runs-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (ii) using any data mining, robots or similar data gathering or extraction methods except as provided by the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: Customer Software will not cause any “in-application” (or “in-app”) purchases to be executed during the rendering of the Service
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://sofy.ai
  train_ai:
    stance: allowed
    text: improvement of the Services (including training the machine learning algorithm to better perform the Services)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SOFY
provenance_date: '2026-11-10'
provider_name: SOFY
provider_slug: sofy
slug: sofy-ai-preferences
source_date: '2026-11-10'
source_filename: sofy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sofy.ai/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SOFY\naid: sofy\nurl: https://sofy.ai/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: improvement of the Services (including training the machine learning algorithm to better perform the Services)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (ii) using any data mining, robots or similar data gathering or extraction methods except as provided by\n    the Services\nagent_purchases:\n  stance: prohibited\n  text: Customer Software\
  \ will not cause any “in-application” (or “in-app”) purchases to be executed during the\n    rendering of the Service\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sofy.ai\n"
source_yaml_url: https://artifacts.apis.io/sofy/ai-preferences/sofy-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from SOFY's own page on 2026-11-10.
synthetic: false
tags:
- Company
- AI Testing
- Test Automation
- Mobile Testing
- QA
- No-Code
- Continuous Testing
- DevOps
---
