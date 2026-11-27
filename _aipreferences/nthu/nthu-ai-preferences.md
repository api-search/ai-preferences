---
api_specs:
- filename: nthu-data-api.yaml
  format: yaml
  label: NTHU Data API
  slug: nthu-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nthu/openapi/_original/nthu-data-api.yaml
- filename: nthu-oauth-api-openapi.yml
  format: yaml
  label: National Tsing Hua University O Auth API
  slug: nthu-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nthu/openapi/nthu-oauth-api-openapi.yml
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
    text: 有條件開放 ： 明確規範其使用方式
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.nthu.edu.tw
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
name: National Tsing Hua University
provenance_date: '2026-11-10'
provider_name: National Tsing Hua University
provider_slug: nthu
slug: nthu-ai-preferences
source_date: '2026-11-10'
source_filename: nthu-ai-preferences.yml
source_heading: AI Preferences
source_page: https://curricul.site.nthu.edu.tw/p/404-1208-248357.php?Lang=zh-tw
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: National Tsing Hua University\naid: nthu\nurl: https://curricul.site.nthu.edu.tw/p/404-1208-248357.php?Lang=zh-tw\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 有條件開放 ： 明確規範其使用方式\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.nthu.edu.tw\n"
source_yaml_url: https://artifacts.apis.io/nthu/ai-preferences/nthu-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from National Tsing Hua University's own page on 2026-11-10.
synthetic: false
tags:
- Education
- Higher Education
- University
- Taiwan
- Public Research University
- Identity
- Authentication
- Open Data
- Campus
- Course Catalog
- Research Repository
- Library
- Identity Federation
---
