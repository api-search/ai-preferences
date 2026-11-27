---
api_specs:
- filename: reson8-auth-api-openapi.yml
  format: yaml
  label: Reson8 Auth API
  slug: reson8-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reson8/openapi/reson8-auth-api-openapi.yml
- filename: reson8-custom-models-api-openapi.yml
  format: yaml
  label: Reson8 Custom Models API
  slug: reson8-custom-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reson8/openapi/reson8-custom-models-api-openapi.yml
- filename: reson8-speech-to-text-api-openapi.yml
  format: yaml
  label: Reson8 Speech to Text API
  slug: reson8-speech-to-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reson8/openapi/reson8-speech-to-text-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape, harvest, or extract data from the Services beyond the normal use of the API.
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
    llms_txt_url: https://www.reson8.dev/llms.txt
    x-probed: https://www.reson8.dev
  train_ai:
    stance: conditional
    text: Reson8 does not use Customer Audio Data or Terminology Lists to train or improve its general models unless the Customer provides explicit, separate, and informed consent to do so.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Reson8
provenance_date: '2026-11-10'
provider_name: Reson8
provider_slug: reson8
slug: reson8-ai-preferences
source_date: '2026-11-10'
source_filename: reson8-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.reson8.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Reson8\naid: reson8\nurl: https://www.reson8.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Reson8 does not use Customer Audio Data or Terminology Lists to train or improve its general models unless\n    the Customer provides explicit, separate, and informed consent to do so.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scrape, harvest, or extract data from the Services beyond the normal use of the API.\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.reson8.dev/llms.txt\n  x-probed: https://www.reson8.dev\n"
source_yaml_url: https://artifacts.apis.io/reson8/ai-preferences/reson8-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Reson8's own page on 2026-11-10.
synthetic: false
tags:
- Speech Recognition
- Speech-to-Text
- Voice AI
- Transcription
- Diarization
- Machine Learning
- Developers
---
