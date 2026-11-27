---
api_specs:
- filename: weatherai-io-openapi.json
  format: json
  label: Decision API
  slug: decision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weatherai-io/openapi/weatherai-io-openapi.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: copy, scrape or bulk-download the Service's output to create a dataset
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://weatherai.io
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
name: weatherAI.io
provenance_date: '2026-11-10'
provider_name: weatherAI.io
provider_slug: weatherai-io
slug: weatherai-io-ai-preferences
source_date: '2026-11-10'
source_filename: weatherai-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.weatherai.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: weatherAI.io\naid: weatherai-io\nurl: https://www.weatherai.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: copy, scrape or bulk-download the Service's output to create a dataset\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://weatherai.io\n"
source_yaml_url: https://artifacts.apis.io/weatherai-io/ai-preferences/weatherai-io-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from weatherAI.io's own page on 2026-11-10.
synthetic: false
tags:
- Weather
- Artificial Intelligence
- Decisions
- Forecast
---
