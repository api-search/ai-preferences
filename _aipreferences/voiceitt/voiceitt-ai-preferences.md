---
api_specs:
- filename: voiceitt-websockets-asyncapi.yml
  format: yaml
  label: Voiceitt WebSockets API
  slug: voiceitt-websockets-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/voiceitt/asyncapi/voiceitt-websockets-asyncapi.yml
- filename: voiceitt-auth-api-openapi.yml
  format: yaml
  label: Voiceitt Auth API
  slug: voiceitt-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voiceitt/openapi/voiceitt-auth-api-openapi.yml
- filename: voiceitt-rec-api-openapi.yml
  format: yaml
  label: Voiceitt Rec API
  slug: voiceitt-rec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voiceitt/openapi/voiceitt-rec-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper or other automated means to access the Services for any purpose
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We may use artificial intelligence (AI) and machine learning technologies to process your Recordings and the Audio Signals.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://voiceitt.com
  train_ai:
    stance: allowed
    text: This license expressly includes the right to use such content to (A) train, develop, and improve machine learning and artificial intelligence models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Voiceitt
provenance_date: '2026-11-10'
provider_name: Voiceitt
provider_slug: voiceitt
slug: voiceitt-ai-preferences
source_date: '2026-11-10'
source_filename: voiceitt-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.voiceitt.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Voiceitt\naid: voiceitt\nurl: https://www.voiceitt.com/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: This license expressly includes the right to use such content to (A) train, develop, and improve machine\n    learning and artificial intelligence models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We may use artificial intelligence (AI) and machine learning technologies to process your Recordings and\n    the Audio Signals.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: use any robot, spider, scraper or other automated means to access the Services for any purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://voiceitt.com\n"
source_yaml_url: https://artifacts.apis.io/voiceitt/ai-preferences/voiceitt-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Voiceitt's own page on 2026-11-10.
synthetic: false
tags:
- Speech Recognition
- Speech-to-Text
- Voice
- Accessibility
- Assistive Technology
- Artificial Intelligence
- Transcription
- Captioning
- Company
- Real-Time
---
