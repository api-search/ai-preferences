---
api_specs:
- filename: ocient-ocient-http-query-api-api-openapi.yml
  format: yaml
  label: Ocient HTTP Query API
  slug: ocient-ocient-http-query-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocient/openapi/ocient-ocient-http-query-api-api-openapi.yml
- filename: ocient-system-information-rest-endpoints-api-openapi.yml
  format: yaml
  label: Ocient System Information REST Endpoints API
  slug: ocient-system-information-rest-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ocient/openapi/ocient-system-information-rest-endpoints-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'You may not: use any “deep-link”, “page-scrape”, “robot”, “spider” or other automated device, program, algorithm or methodology'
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
    ai_txt_url: https://ocient.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://ocient.com/llms.txt
    x-probed: https://ocient.com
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
name: Ocient
provenance_date: '2026-11-10'
provider_name: Ocient
provider_slug: ocient
slug: ocient-ai-preferences
source_date: '2026-11-10'
source_filename: ocient-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ocient.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ocient\naid: ocient\nurl: https://ocient.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'You may not: use any “deep-link”, “page-scrape”, “robot”, “spider” or other automated device, program,\n    algorithm or methodology'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://ocient.com/ai.txt\n \
  \ llms_txt_url: https://ocient.com/llms.txt\n  x-probed: https://ocient.com\n"
source_yaml_url: https://artifacts.apis.io/ocient/ai-preferences/ocient-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Ocient's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data
- Analytics
- Data Warehouse
- Database
- SQL
- Artificial Intelligence
- Machine Learning
- Big Data
- Geospatial
- A2A
---
