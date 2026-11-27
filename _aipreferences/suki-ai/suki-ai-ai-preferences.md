---
api_specs:
- filename: suki-ai-ambient-content-api-openapi.yml
  format: yaml
  label: Suki AI Ambient Content API
  slug: suki-ai-ambient-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-ambient-content-api-openapi.yml
- filename: suki-ai-ambient-sessions-api-openapi.yml
  format: yaml
  label: Suki AI Ambient Sessions API
  slug: suki-ai-ambient-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-ambient-sessions-api-openapi.yml
- filename: suki-ai-authentication-api-openapi.yml
  format: yaml
  label: Suki AI Authentication API
  slug: suki-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-authentication-api-openapi.yml
- filename: suki-ai-feedback-api-openapi.yml
  format: yaml
  label: Suki AI Feedback API
  slug: suki-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-feedback-api-openapi.yml
- filename: suki-ai-form-filling-content-api-openapi.yml
  format: yaml
  label: Suki AI Form Filling Content API
  slug: suki-ai-form-filling-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-form-filling-content-api-openapi.yml
- filename: suki-ai-form-filling-sessions-api-openapi.yml
  format: yaml
  label: Suki AI Form Filling Sessions API
  slug: suki-ai-form-filling-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-form-filling-sessions-api-openapi.yml
- filename: suki-ai-info-api-openapi.yml
  format: yaml
  label: Suki AI Info API
  slug: suki-ai-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-info-api-openapi.yml
- filename: suki-ai-notifications-api-openapi.yml
  format: yaml
  label: Suki AI Notifications API
  slug: suki-ai-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-notifications-api-openapi.yml
- filename: suki-ai-user-preferences-api-openapi.yml
  format: yaml
  label: Suki AI User Preferences API
  slug: suki-ai-user-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-user-preferences-api-openapi.yml
- filename: suki-ai-content-api-openapi.yml
  format: yaml
  label: Suki AI Content API
  slug: suki-ai-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-content-api-openapi.yml
- filename: suki-ai-preferences-api-openapi.yml
  format: yaml
  label: Suki AI Preferences API
  slug: suki-ai-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-preferences-api-openapi.yml
- filename: suki-ai-sessions-api-openapi.yml
  format: yaml
  label: Suki AI Sessions API
  slug: suki-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-sessions-api-openapi.yml
- filename: suki-ai-templates-api-openapi.yml
  format: yaml
  label: Suki AI Templates API
  slug: suki-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suki-ai/openapi/suki-ai-templates-api-openapi.yml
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
    llms_txt_url: null
    x-probed: https://www.suki.ai
  train_ai:
    stance: allowed
    text: Suki may access Authorized User account(s), including without limitation Customer Data, to respond to service or technical problems and for the purpose of using the Customer Data for system tuning, grammar tuning, training of acoustic models and other models, tools and algorithms.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Suki AI
provenance_date: '2026-11-10'
provider_name: Suki AI
provider_slug: suki-ai
slug: suki-ai-ai-preferences
source_date: '2026-11-10'
source_filename: suki-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.suki.ai/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Suki AI\naid: suki-ai\nurl: https://www.suki.ai/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Suki may access Authorized User account(s), including without limitation Customer Data, to respond to service\n    or technical problems and for the purpose of using the Customer Data for system tuning, grammar tuning, training\n    of acoustic models and other models, tools and algorithms.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text:\
  \ null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.suki.ai\n"
source_yaml_url: https://artifacts.apis.io/suki-ai/ai-preferences/suki-ai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Suki AI's own page on 2026-11-10.
synthetic: false
tags:
- Healthcare
- Ambient AI
- Clinical Documentation
- Voice AI
- Speech Recognition
- EHR Integration
- SDK
- Dictation
- Real-Time
---
