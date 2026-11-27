---
api_specs:
- filename: fitbit-user-api-openapi.yml
  format: yaml
  label: Fitbit User API
  slug: fitbit-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitbit/openapi/fitbit-user-api-openapi.yml
- filename: fitbit-foods-api-openapi.yml
  format: yaml
  label: Fitbit Foods API
  slug: fitbit-foods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitbit/openapi/fitbit-foods-api-openapi.yml
- filename: fitbit-oauth2-api-openapi.yml
  format: yaml
  label: Fitbit Oauth2 API
  slug: fitbit-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitbit/openapi/fitbit-oauth2-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: access the Fitbit Service or Fitbit Content through the use of any mechanism other than through the use of an Authorized Connection, Fitbit Service, or Fitbit API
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
    x-probed: https://fitbit.com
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
name: Fitbit
provenance_date: '2026-11-09'
provider_name: Fitbit
provider_slug: fitbit
slug: fitbit-ai-preferences
source_date: '2026-11-09'
source_filename: fitbit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://support.google.com:443/product-documentation/answer/14816019
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fitbit\naid: fitbit\nurl: https://support.google.com:443/product-documentation/answer/14816019\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://dev.fitbit.com/legal/platform-terms-of-service/\n  - https://support.google.com:443/product-documentation/answer/14816019\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: access the Fitbit Service or Fitbit Content through the use of any mechanism other than through the use\n \
  \   of an Authorized Connection, Fitbit Service, or Fitbit API\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://fitbit.com\n"
source_yaml_url: https://artifacts.apis.io/fitbit/ai-preferences/fitbit-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Fitbit's own page on 2026-11-09.
synthetic: false
tags:
- Wearables
- Health
- Fitness
- Activity Tracking
- Heart Rate
- Sleep
- Google
- IoT
- Wellness
---
