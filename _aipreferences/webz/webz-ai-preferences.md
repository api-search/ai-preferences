---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: including using any robot, spider, site search or retrieval application, or other manual or automatic device or process to retrieve, index, or data-mine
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
    llms_txt_url: https://www.webz.io/llms.txt
    x-probed: https://www.webz.io
  train_ai:
    stance: conditional
    text: use Content or any other information, material and data available on or provided by the Website and/or Services for AI training (LLM purposes) , if such use is prohibited with respect to such Content, including where the “AI_allow” field included thereunder appears as “false”
  train_genai:
    stance: conditional
    text: use Content or any other information, material and data available on or provided by the Website and/or Services for AI training (LLM purposes) , if such use is prohibited with respect to such Content, including where the “AI_allow” field included thereunder appears as “false”
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Webz.io
provenance_date: '2026-11-10'
provider_name: Webz.io
provider_slug: webz
slug: webz-ai-preferences
source_date: '2026-11-10'
source_filename: webz-ai-preferences.yml
source_heading: AI Preferences
source_page: https://webz.io/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Webz.io\naid: webz\nurl: https://webz.io/tos/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use Content or any other information, material and data available on or provided by the Website and/or Services\n    for AI training (LLM purposes) , if such use is prohibited with respect to such Content, including where the\n    “AI_allow” field included thereunder appears as “false”\ntrain_genai:\n  stance: conditional\n  text: use Content or any other information, material and data available on or provided by the Website and/or Services\n    for AI training (LLM purposes) , if such use is\
  \ prohibited with respect to such Content, including where the\n    “AI_allow” field included thereunder appears as “false”\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: including using any robot, spider, site search or retrieval application, or other manual or automatic device\n    or process to retrieve, index, or data-mine\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.webz.io/llms.txt\n  x-probed: https://www.webz.io\n"
source_yaml_url: https://artifacts.apis.io/webz/ai-preferences/webz-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Webz.io's own page on 2026-11-10.
synthetic: false
tags:
- News Data
- Web Data
- Web Scraping
- Dark Web
- deep-web
- Cybersecurity
- Threat Intelligence
- Data Breaches
- pii-monitoring
- OSINT
- reviews-data
- AI Training Data
- Media Monitoring
---
