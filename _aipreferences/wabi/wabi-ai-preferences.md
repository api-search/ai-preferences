---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any bot, crawler, spider, or other automated script or software to scrape or build a database from the Service or any Mini-Apps;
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
    content_signals: true
    llms_txt_url: https://wabi.ai/llms.txt
    x-probed: https://wabi.ai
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
name: Wabi
provenance_date: '2026-11-10'
provider_name: Wabi
provider_slug: wabi
slug: wabi-ai-preferences
source_date: '2026-11-10'
source_filename: wabi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://wabi.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wabi\naid: wabi\nurl: https://wabi.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any bot, crawler, spider, or other automated script or software to scrape or build a database from the\n    Service or any Mini-Apps;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://wabi.ai/llms.txt\n\
  \  x-probed: https://wabi.ai\n"
source_yaml_url: https://artifacts.apis.io/wabi/ai-preferences/wabi-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Wabi's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- App Builder
- No-Code
- Personal Software
- Mini Apps
- Consumer
- Generative AI
---
