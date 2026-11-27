---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: When you do, it receives a token that lets it read, write, change and delete in that app on your behalf, within the scope you gave it.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You may connect an AI assistant you already use (such as Claude or ChatGPT) or any other software that speaks MCP or our API.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://mypinpal.com/llms.txt
    x-probed: https://mypinpal.com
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
name: mypinpal-com
provenance_date: '2026-11-10'
provider_name: mypinpal-com
provider_slug: mypinpal-com
slug: mypinpal-com-ai-preferences
source_date: '2026-11-10'
source_filename: mypinpal-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mypinpal.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: mypinpal-com\naid: mypinpal-com\nurl: https://mypinpal.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may connect an AI assistant you already use (such as Claude or ChatGPT) or any other software that speaks\n    MCP or our API.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: When you do, it receives a token that lets it read, write, change and delete in that app on your behalf,\n    within the scope you gave it.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://mypinpal.com/llms.txt\n  x-probed: https://mypinpal.com\n"
source_yaml_url: https://artifacts.apis.io/mypinpal-com/ai-preferences/mypinpal-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from mypinpal-com's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Productivity
- Notes
- Project
- Sweden
---
