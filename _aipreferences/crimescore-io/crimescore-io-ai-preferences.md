---
api_specs:
- filename: crimescore-io-geocode-api-openapi.yml
  format: yaml
  label: crimescore-io Geocode API
  slug: crimescore-io-geocode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crimescore-io/openapi/crimescore-io-geocode-api-openapi.yml
- filename: crimescore-io-incidents-api-openapi.yml
  format: yaml
  label: crimescore-io Incidents API
  slug: crimescore-io-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crimescore-io/openapi/crimescore-io-incidents-api-openapi.yml
- filename: crimescore-io-score-api-openapi.yml
  format: yaml
  label: crimescore-io Score API
  slug: crimescore-io-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crimescore-io/openapi/crimescore-io-score-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Reverse-engineer, decompile, scrape, or attempt to derive the underlying model, training data, or feature engineering of the Service.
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
    ai_txt_url: https://crimescore.io/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://crimescore.io/llms.txt
    x-probed: https://crimescore.io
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
name: crimescore-io
provenance_date: '2026-11-09'
provider_name: crimescore-io
provider_slug: crimescore-io
slug: crimescore-io-ai-preferences
source_date: '2026-11-09'
source_filename: crimescore-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://crimescore.io/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: crimescore-io\naid: crimescore-io\nurl: https://crimescore.io/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Reverse-engineer, decompile, scrape, or attempt to derive the underlying model, training data, or feature\n    engineering of the Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://crimescore.io/ai.txt\n\
  \  llms_txt_url: https://crimescore.io/llms.txt\n  x-probed: https://crimescore.io\n"
source_yaml_url: https://artifacts.apis.io/crimescore-io/ai-preferences/crimescore-io-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from crimescore-io's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Safety
- Real Estate
- Data
- Mapping
---
