---
api_specs:
- filename: kintsugi-health-feedback-api-openapi.yml
  format: yaml
  label: Kintsugi Health Feedback API
  slug: kintsugi-health-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kintsugi-health/openapi/kintsugi-health-feedback-api-openapi.yml
- filename: kintsugi-health-initiate-api-openapi.yml
  format: yaml
  label: Kintsugi Health Initiate API
  slug: kintsugi-health-initiate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kintsugi-health/openapi/kintsugi-health-initiate-api-openapi.yml
- filename: kintsugi-health-kintsugi-health-api-api-openapi.yml
  format: yaml
  label: Kintsugi Health Kintsugi Health API
  slug: kintsugi-health-kintsugi-health-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kintsugi-health/openapi/kintsugi-health-kintsugi-health-api-api-openapi.yml
- filename: kintsugi-health-predict-api-openapi.yml
  format: yaml
  label: Kintsugi Health Predict API
  slug: kintsugi-health-predict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kintsugi-health/openapi/kintsugi-health-predict-api-openapi.yml
- filename: kintsugi-health-prediction-api-openapi.yml
  format: yaml
  label: Kintsugi Health Prediction API
  slug: kintsugi-health-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kintsugi-health/openapi/kintsugi-health-prediction-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using manual or automated software or other means to access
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
    x-probed: https://www.kintsugihealth.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Kintsugi Health
provenance_date: '2026-11-09'
provider_name: Kintsugi Health
provider_slug: kintsugi-health
slug: kintsugi-health-ai-preferences
source_date: '2026-11-09'
source_filename: kintsugi-health-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.kintsugihealth.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kintsugi Health\naid: kintsugi-health\nurl: https://www.kintsugihealth.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using manual or automated software or other means to access\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.kintsugihealth.com\n"
source_yaml_url: https://artifacts.apis.io/kintsugi-health/ai-preferences/kintsugi-health-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Kintsugi Health's own page on 2026-11-09.
synthetic: false
tags:
- Health Tech
- Artificial Intelligence
- Voice Analytics
- Mental Health
- Digital Health
---
