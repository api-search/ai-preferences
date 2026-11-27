---
api_specs:
- filename: facesign-ai-avatars-api-openapi.yml
  format: yaml
  label: FaceSign Avatars API
  slug: facesign-ai-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facesign-ai/openapi/facesign-ai-avatars-api-openapi.yml
- filename: facesign-ai-langs-api-openapi.yml
  format: yaml
  label: FaceSign Langs API
  slug: facesign-ai-langs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facesign-ai/openapi/facesign-ai-langs-api-openapi.yml
- filename: facesign-ai-sessions-api-openapi.yml
  format: yaml
  label: FaceSign Sessions API
  slug: facesign-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/facesign-ai/openapi/facesign-ai-sessions-api-openapi.yml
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
    content_signals: true
    llms_txt_url: null
    x-probed: https://www.facesign.ai
  train_ai:
    stance: conditional
    text: to improve the Services using de-identified, aggregated data that does not include Biometric Data
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: FaceSign
provenance_date: '2026-11-09'
provider_name: FaceSign
provider_slug: facesign-ai
slug: facesign-ai-ai-preferences
source_date: '2026-11-09'
source_filename: facesign-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.facesign.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FaceSign\naid: facesign-ai\nurl: https://www.facesign.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: to improve the Services using de-identified, aggregated data that does not include Biometric Data\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.facesign.ai\n"
source_yaml_url: https://artifacts.apis.io/facesign-ai/ai-preferences/facesign-ai-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from FaceSign's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Identity Verification
- Deepfake Detection
- Liveness Detection
- Biometrics
---
