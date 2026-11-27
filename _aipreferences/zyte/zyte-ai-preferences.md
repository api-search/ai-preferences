---
api_specs:
- filename: zyte-extract-api-openapi.yml
  format: yaml
  label: Zyte Extract API
  slug: zyte-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyte/openapi/zyte-extract-api-openapi.yml
- filename: zyte-stats-api-openapi.yml
  format: yaml
  label: Zyte Stats API
  slug: zyte-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zyte/openapi/zyte-stats-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: conditional
    text: Use of the Services or creation of an Account by any automated system (including, without limitation, an AI agent or scripted process) constitutes acceptance of these Terms by the natural or legal person who developed, deployed, or operates such system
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
    llms_txt_url: https://www.zyte.com/llms.txt
    x-probed: https://www.zyte.com
  train_ai:
    stance: allowed
    text: Zyte may utilize Service Data, Data Feeds, code, content, and all other data from the Services for product development and product training purposes.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Zyte
provenance_date: '2026-11-10'
provider_name: Zyte
provider_slug: zyte
slug: zyte-ai-preferences
source_date: '2026-11-10'
source_filename: zyte-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.zyte.com/terms-policies/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zyte\naid: zyte\nurl: https://www.zyte.com/terms-policies/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Zyte may utilize Service Data, Data Feeds, code, content, and all other data from the Services for product\n    development and product training purposes.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Use of the Services or creation of an Account by any automated system (including, without limitation, an\n    AI agent or scripted process) constitutes acceptance of these Terms\
  \ by the natural or legal person who developed,\n    deployed, or operates such system\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.zyte.com/llms.txt\n  x-probed: https://www.zyte.com\n"
source_yaml_url: https://artifacts.apis.io/zyte/ai-preferences/zyte-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
summary_line: 2 quoted statements, read from Zyte's own page on 2026-11-10.
synthetic: false
tags:
- Crawling
- Data Extraction
- Web Scraping
- Proxies
- Browser Automation
- Anti-Ban
- SERP
- Agent Skills
- Developer Tools
---
