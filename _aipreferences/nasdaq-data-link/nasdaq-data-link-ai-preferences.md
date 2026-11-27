---
api_specs:
- filename: postman
  format: yaml
  label: Nasdaq Data Link REST API for Real-Time or Delayed Data
  slug: nasdaq-data-link-rest-api-for-real-time-or-delayed-data
  spec_type: Postman
  url: https://github.com/Nasdaq/NasdaqCloudDataService-REST-API/tree/main/restapi/postman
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
    stance: conditional
    text: Client shall comply with any Provider specifications or requirements for access to the Nasdaq Information, including the Nasdaq Artificial Intelligence Policy available here
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://data.nasdaq.com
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
name: Nasdaq Data Link
provenance_date: '2026-11-10'
provider_name: Nasdaq Data Link
provider_slug: nasdaq-data-link
slug: nasdaq-data-link-ai-preferences
source_date: '2026-11-10'
source_filename: nasdaq-data-link-ai-preferences.yml
source_heading: AI Preferences
source_page: https://data.nasdaq.com/termsandconditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nasdaq Data Link\naid: nasdaq-data-link\nurl: https://data.nasdaq.com/termsandconditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Client shall comply with any Provider specifications or requirements for access to the Nasdaq Information,\n    including the Nasdaq Artificial Intelligence Policy available here\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://data.nasdaq.com\n"
source_yaml_url: https://artifacts.apis.io/nasdaq-data-link/ai-preferences/nasdaq-data-link-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Nasdaq Data Link's own page on 2026-11-10.
synthetic: false
tags:
- Financial Data
- Stock Market
- Market Data
- Economic Data
- Alternative Data
- Time Series
- Open Data
- Public APIs
---
