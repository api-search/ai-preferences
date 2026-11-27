---
api_specs:
- filename: picomes-openapi-generated.yml
  format: yaml
  label: Picomes API
  slug: picomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picomes/openapi/_ae-authored/picomes-openapi-generated.yml
- filename: picomes-graph-api-openapi.yml
  format: yaml
  label: Picomes Graph API
  slug: picomes-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picomes/openapi/picomes-graph-api-openapi.yml
- filename: picomes-pico-webhooks-api-openapi.yml
  format: yaml
  label: Picomes Pico Webhooks API
  slug: picomes-pico-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picomes/openapi/picomes-pico-webhooks-api-openapi.yml
- filename: picomes-uploads-api-openapi.yml
  format: yaml
  label: Picomes Uploads API
  slug: picomes-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/picomes/openapi/picomes-uploads-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any means of automated data collection (“scraping”) or indexing (“crawling”), including by use of data mining tools, scripts, repeated data requests, automated systems (“robots”), or any other method to collect, copy, or aggregate information hosted on the Site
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
    x-probed: https://www.picomes.com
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
name: Picomes
provenance_date: '2026-11-10'
provider_name: Picomes
provider_slug: picomes
slug: picomes-ai-preferences
source_date: '2026-11-10'
source_filename: picomes-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.picomes.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Picomes\naid: picomes\nurl: https://www.picomes.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any means of automated data collection (“scraping”) or indexing (“crawling”), including by use of data\n    mining tools, scripts, repeated data requests, automated systems (“robots”), or any other method to collect,\n    copy, or aggregate information hosted on the Site\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.picomes.com\n"
source_yaml_url: https://artifacts.apis.io/picomes/ai-preferences/picomes-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Picomes's own page on 2026-11-10.
synthetic: false
tags:
- Manufacturing
- MES
- IoT
- ErrorProofing
- Software
---
