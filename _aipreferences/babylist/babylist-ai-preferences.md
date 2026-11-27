---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper or other automated means to access, data-mine, data-crawl, scrap or index the Services in any manner
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: By using an AI Chatbot, You agree that Input may be collected, monitored, retained, and used by Babylist and its service providers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.babylist.com/llms.txt
    x-probed: https://babylist.com
  train_ai:
    stance: conditional
    text: grant Babylist a perpetual, irrevocable, royalty-free license to use, incorporate, and build upon that AI Feedback for any purpose, including to operate, improve, and develop an AI Chatbot
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BabyList
provenance_date: '2026-11-09'
provider_name: BabyList
provider_slug: babylist
slug: babylist-ai-preferences
source_date: '2026-11-09'
source_filename: babylist-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.babylist.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BabyList\naid: babylist\nurl: https://www.babylist.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: grant Babylist a perpetual, irrevocable, royalty-free license to use, incorporate, and build upon that AI\n    Feedback for any purpose, including to operate, improve, and develop an AI Chatbot\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: By using an AI Chatbot, You agree that Input may be collected, monitored, retained, and used by Babylist\n    and its service providers\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper or other automated means to access, data-mine, data-crawl, scrap or index\n    the Services in any manner\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.babylist.com/llms.txt\n  x-probed: https://babylist.com\n"
source_yaml_url: https://artifacts.apis.io/babylist/ai-preferences/babylist-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from BabyList's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Baby Registry
- E-Commerce
- Retail
- Family
- Parenting
- Health
- Shopping
---
