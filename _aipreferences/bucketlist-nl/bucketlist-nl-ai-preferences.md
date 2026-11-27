---
api_specs:
- filename: bucketlist-nl-droom-van-de-dag-api-openapi.yml
  format: yaml
  label: Bucketlist.nl Dream of the Day API Droom Van De Dag API
  slug: bucketlist-nl-droom-van-de-dag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bucketlist-nl/openapi/bucketlist-nl-droom-van-de-dag-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scraping die de dienst belast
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
    llms_txt_url: https://bucketlist.nl/llms.txt
    x-probed: https://bucketlist.nl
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
name: Bucketlist.nl Dream of the Day API
provenance_date: '2026-11-09'
provider_name: Bucketlist.nl Dream of the Day API
provider_slug: bucketlist-nl
slug: bucketlist-nl-ai-preferences
source_date: '2026-11-09'
source_filename: bucketlist-nl-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bucketlist.nl/algemene-voorwaarden
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bucketlist.nl Dream of the Day API\naid: bucketlist-nl\nurl: https://bucketlist.nl/algemene-voorwaarden\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scraping die de dienst belast\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bucketlist.nl/llms.txt\n  x-probed: https://bucketlist.nl\n"
source_yaml_url: https://artifacts.apis.io/bucketlist-nl/ai-preferences/bucketlist-nl-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Bucketlist.nl Dream of the Day API's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Travel
- Lifestyle
- Bucket-List
- Netherlands
---
