---
api_specs:
- filename: blackflagalert-com-api-openapi.json
  format: json
  label: Black Flag Alert Open API v2 API
  slug: black-flag-alert-open-api-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackflagalert-com/openapi/_original/blackflagalert-com-api-openapi.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape, mirror, frame, or otherwise systematically extract Content (other than via our API on its published terms)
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
    llms_txt_url: https://blackflagalert.com/llms.txt
    x-probed: https://blackflagalert.com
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
name: Black Flag Alert
provenance_date: '2026-11-09'
provider_name: Black Flag Alert
provider_slug: blackflagalert-com
slug: blackflagalert-com-ai-preferences
source_date: '2026-11-09'
source_filename: blackflagalert-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://blackflagalert.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Black Flag Alert\naid: blackflagalert-com\nurl: https://blackflagalert.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape, mirror, frame, or otherwise systematically extract Content (other than via our API on its published\n    terms)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://blackflagalert.com/llms.txt\n  x-probed: https://blackflagalert.com\n"
source_yaml_url: https://artifacts.apis.io/blackflagalert-com/ai-preferences/blackflagalert-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Black Flag Alert's own page on 2026-11-09.
synthetic: false
tags:
- Credit Intelligence
- Company Data
- Risk Scoring
- UK Companies
- Financial Services
---
