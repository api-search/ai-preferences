---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, site search/retrieval application, or other manual or automatic device or process to download, access, retrieve, index, “data mine”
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
    x-probed: https://timesolv.com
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
name: TimeSolv
provenance_date: '2026-11-10'
provider_name: TimeSolv
provider_slug: timesolv
slug: timesolv-ai-preferences
source_date: '2026-11-10'
source_filename: timesolv-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.timesolv.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TimeSolv\naid: timesolv\nurl: https://www.timesolv.com/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, site search/retrieval application, or other manual or automatic device or process\n    to download, access, retrieve, index, “data mine”\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://timesolv.com\n"
source_yaml_url: https://artifacts.apis.io/timesolv/ai-preferences/timesolv-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from TimeSolv's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Legal Tech
- Time Tracking
- Billing
- Software-as-a-Service
- Practice Management
---
