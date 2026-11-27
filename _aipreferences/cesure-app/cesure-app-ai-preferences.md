---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: it acts at your request within what you allowed on the linking page
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: If you link an AI assistant such as ChatGPT or Claude to your account, it acts at your request within what you allowed on the linking page — seeing, reading and saving scores
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cesure.app/llms.txt
    x-probed: https://cesure.app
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
name: Cesure
provenance_date: '2026-11-09'
provider_name: Cesure
provider_slug: cesure-app
slug: cesure-app-ai-preferences
source_date: '2026-11-09'
source_filename: cesure-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cesure.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cesure\naid: cesure-app\nurl: https://cesure.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: If you link an AI assistant such as ChatGPT or Claude to your account, it acts at your request within what\n    you allowed on the linking page — seeing, reading and saving scores\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: it acts at your request within what you allowed on the linking page\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cesure.app/llms.txt\n  x-probed: https://cesure.app\n"
source_yaml_url: https://artifacts.apis.io/cesure-app/ai-preferences/cesure-app-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Cesure's own page on 2026-11-09.
synthetic: false
tags:
- Music
- Guitar
- Artificial Intelligence
- Web App
- Collaboration
---
