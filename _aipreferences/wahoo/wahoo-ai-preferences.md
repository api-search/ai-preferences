---
api_specs:
- filename: wahoo-permissions-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Permissions API
  slug: wahoo-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-permissions-api-openapi.yml
- filename: wahoo-plans-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Plans API
  slug: wahoo-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-plans-api-openapi.yml
- filename: wahoo-power-zones-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Power Zones API
  slug: wahoo-power-zones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-power-zones-api-openapi.yml
- filename: wahoo-routes-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Routes API
  slug: wahoo-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-routes-api-openapi.yml
- filename: wahoo-users-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Users API
  slug: wahoo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-users-api-openapi.yml
- filename: wahoo-workout-file-uploads-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Workout File Uploads API
  slug: wahoo-workout-file-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-workout-file-uploads-api-openapi.yml
- filename: wahoo-workout-summaries-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Workout Summaries API
  slug: wahoo-workout-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-workout-summaries-api-openapi.yml
- filename: wahoo-workouts-api-openapi.yml
  format: yaml
  label: Wahoo Fitness Workouts API
  slug: wahoo-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wahoo/openapi/wahoo-workouts-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You cannot use web scraping, web harvesting, or web data extraction methods to extract data from the Wahoo Platform.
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
    x-probed: https://www.wahoofitness.com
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
name: Wahoo Fitness
provenance_date: '2026-11-10'
provider_name: Wahoo Fitness
provider_slug: wahoo
slug: wahoo-ai-preferences
source_date: '2026-11-10'
source_filename: wahoo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.wahoofitness.com/wahoo-api-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wahoo Fitness\naid: wahoo\nurl: https://www.wahoofitness.com/wahoo-api-agreement\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You cannot use web scraping, web harvesting, or web data extraction methods to extract data from the Wahoo\n    Platform.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://www.wahoofitness.com\n"
source_yaml_url: https://artifacts.apis.io/wahoo/ai-preferences/wahoo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Wahoo Fitness's own page on 2026-11-10.
synthetic: false
tags:
- Fitness
- Cycling
- Endurance Training
- Bike Computers
- Smart Trainers
- Indoor Cycling
- Heart Rate
- Power Meters
- GPS
- Wearables
- Hardware
- FIT Files
- Webhook
- OAuth
- Authentication
---
