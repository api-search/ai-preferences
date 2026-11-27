---
api_specs:
- filename: 42min-us-api-openapi.yml
  format: yaml
  label: 42min API API
  slug: 42min-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/42min-us/openapi/_original/42min-us-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Harvest, scrape, enumerate, scan, or otherwise extract booking pages, Invitee Data, calendar data, or any other data from the Service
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
    llms_txt_url: https://42min.us/llms.txt
    x-probed: https://42min.us
  train_ai:
    stance: prohibited
    text: do not use such data to train artificial intelligence or machine-learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 42min
provenance_date: '2026-11-09'
provider_name: 42min
provider_slug: 42min-us
slug: 42min-us-ai-preferences
source_date: '2026-11-09'
source_filename: 42min-us-ai-preferences.yml
source_heading: AI Preferences
source_page: https://42min.us/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 42min\naid: 42min-us\nurl: https://42min.us/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: do not use such data to train artificial intelligence or machine-learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Harvest, scrape, enumerate, scan, or otherwise extract booking pages, Invitee Data, calendar data, or any\n    other data from the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://42min.us/llms.txt\n  x-probed: https://42min.us\n"
source_yaml_url: https://artifacts.apis.io/42min-us/ai-preferences/42min-us-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from 42min's own page on 2026-11-09.
synthetic: false
tags:
- Scheduling
- Free
- Webhook
- Automation
---
