---
api_specs:
- filename: fitbark-activity-api-openapi.yml
  format: yaml
  label: FitBark Activity API
  slug: fitbark-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitbark/openapi/fitbark-activity-api-openapi.yml
- filename: fitbark-dog-api-openapi.yml
  format: yaml
  label: FitBark Dog API
  slug: fitbark-dog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitbark/openapi/fitbark-dog-api-openapi.yml
- filename: fitbark-goals-api-openapi.yml
  format: yaml
  label: FitBark Goals API
  slug: fitbark-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitbark/openapi/fitbark-goals-api-openapi.yml
- filename: fitbark-user-api-openapi.yml
  format: yaml
  label: FitBark User API
  slug: fitbark-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitbark/openapi/fitbark-user-api-openapi.yml
- filename: fitbark-oauth-api-openapi.yml
  format: yaml
  label: FitBark O Auth API
  slug: fitbark-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fitbark/openapi/fitbark-oauth-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the FitBark Platform or other FitBark web assets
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
    x-probed: https://fitbark.com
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
name: FitBark
provenance_date: '2026-11-09'
provider_name: FitBark
provider_slug: fitbark
slug: fitbark-ai-preferences
source_date: '2026-11-09'
source_filename: fitbark-ai-preferences.yml
source_heading: AI Preferences
source_page: https://help.fitbark.com/en/articles/6490193-api-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FitBark\naid: fitbark\nurl: https://help.fitbark.com/en/articles/6490193-api-terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the FitBark\n    Platform or other FitBark web assets\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n \
  \ ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://fitbark.com\n"
source_yaml_url: https://artifacts.apis.io/fitbark/ai-preferences/fitbark-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from FitBark's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Dogs
- Pets
- Wearables
- Activity Tracking
- Health
- IoT
- Fitness
---
