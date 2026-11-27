---
api_specs:
- filename: actionpower-nlp-api-openapi.yml
  format: yaml
  label: Actionpower NLP API
  slug: actionpower-nlp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionpower/openapi/actionpower-nlp-api-openapi.yml
- filename: actionpower-stt-api-openapi.yml
  format: yaml
  label: Actionpower STT API
  slug: actionpower-stt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionpower/openapi/actionpower-stt-api-openapi.yml
- filename: actionpower-tts-api-openapi.yml
  format: yaml
  label: Actionpower TTS API
  slug: actionpower-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionpower/openapi/actionpower-tts-api-openapi.yml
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
    llms_txt_url: https://daglo.ai/llms.txt
    x-probed: https://daglo.ai
  train_ai:
    stance: conditional
    text: The Company may, only where it has obtained the member's consent, use Records as machine learning data
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Actionpower
provenance_date: '2026-11-09'
provider_name: Actionpower
provider_slug: actionpower
slug: actionpower-ai-preferences
source_date: '2026-11-09'
source_filename: actionpower-ai-preferences.yml
source_heading: AI Preferences
source_page: https://daglo.ai/d/en/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Actionpower\naid: actionpower\nurl: https://daglo.ai/d/en/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: The Company may, only where it has obtained the member's consent, use Records as machine learning data\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://daglo.ai/llms.txt\n\
  \  x-probed: https://daglo.ai\n"
source_yaml_url: https://artifacts.apis.io/actionpower/ai-preferences/actionpower-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Actionpower's own page on 2026-11-09.
synthetic: false
tags:
- Speech Recognition
- Speech-to-Text
- Text-to-Speech
- Natural Language Processing
- Artificial Intelligence
- Transcription
- Voice
- Meeting Intelligence
- gRPC
- South Korea
---
