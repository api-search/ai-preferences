---
api_specs:
- filename: sendbird-channels-api-openapi.yml
  format: yaml
  label: Sendbird Channels API
  slug: sendbird-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendbird/openapi/sendbird-channels-api-openapi.yml
- filename: sendbird-messages-api-openapi.yml
  format: yaml
  label: Sendbird Messages API
  slug: sendbird-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendbird/openapi/sendbird-messages-api-openapi.yml
- filename: sendbird-moderation-api-openapi.yml
  format: yaml
  label: Sendbird Moderation API
  slug: sendbird-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendbird/openapi/sendbird-moderation-api-openapi.yml
- filename: sendbird-users-api-openapi.yml
  format: yaml
  label: Sendbird Users API
  slug: sendbird-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendbird/openapi/sendbird-users-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any method to extract data from the AI Services other than as permitted through the APIs
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: SendBird may use artificial intelligence and machine learning technologies
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://sendbird.com/llms.txt
    x-probed: https://sendbird.com
  train_ai:
    stance: prohibited
    text: SendBird will not use Customer instructions, queries, or textual cues, voice inputs, call data, conversation history, or other inputs submitted to the AI Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sendbird
provenance_date: '2026-11-10'
provider_name: Sendbird
provider_slug: sendbird
slug: sendbird-ai-preferences
source_date: '2026-11-10'
source_filename: sendbird-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sendbird.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sendbird\naid: sendbird\nurl: https://sendbird.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: SendBird will not use Customer instructions, queries, or textual cues, voice inputs, call data, conversation\n    history, or other inputs submitted to the AI Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: SendBird may use artificial intelligence and machine learning technologies\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any method to extract data from the AI Services\
  \ other than as permitted through the APIs\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://sendbird.com/llms.txt\n  x-probed: https://sendbird.com\n"
source_yaml_url: https://artifacts.apis.io/sendbird/ai-preferences/sendbird-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Sendbird's own page on 2026-11-10.
synthetic: false
tags:
- Customer Service
- Voice
- Video
- Omnichannel
- WhatsApp
- SMS
---
