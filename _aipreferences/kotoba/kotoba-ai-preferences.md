---
api_specs:
- filename: kotoba-transcriptionapi-api-openapi.yml
  format: yaml
  label: Kotoba Transcription API
  slug: kotoba-transcriptionapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kotoba/openapi/kotoba-transcriptionapi-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use any robot, spider, scraper, crawler, or other automated means to access the Services for any purpose without our prior written permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Where Enterprise Third-Party AI Provider Features are enabled, OpenAI, Google, and Microsoft may process User Content as necessary to provide those features
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://kotoba.tech
  train_ai:
    stance: conditional
    text: If you are using the Services as an individual (non-enterprise) user, you further grant Kotoba the right to use, and to disclose to our Japanese affiliate and service providers that process User Content on our behalf, your User Content to develop, improve, and train Kotoba's machine learning models and related technologies.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Kotoba
provenance_date: '2026-11-09'
provider_name: Kotoba
provider_slug: kotoba
slug: kotoba-ai-preferences
source_date: '2026-11-09'
source_filename: kotoba-ai-preferences.yml
source_heading: AI Preferences
source_page: https://dashboard.kotobatech.ai/terms_en.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kotoba\naid: kotoba\nurl: https://dashboard.kotobatech.ai/terms_en.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: If you are using the Services as an individual (non-enterprise) user, you further grant Kotoba the right\n    to use, and to disclose to our Japanese affiliate and service providers that process User Content on our behalf,\n    your User Content to develop, improve, and train Kotoba's machine learning models and related technologies.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Where Enterprise Third-Party AI Provider Features\
  \ are enabled, OpenAI, Google, and Microsoft may process\n    User Content as necessary to provide those features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use any robot, spider, scraper, crawler, or other automated means to access the Services for\n    any purpose without our prior written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://kotoba.tech\n"
source_yaml_url: https://artifacts.apis.io/kotoba/ai-preferences/kotoba-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Kotoba's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Machine Learning
- Voice
- Speech Recognition
- Speech-to-Text
- Text-to-Speech
- Translation
- Real-Time
- WebSocket
- Audio
- Transcription
---
