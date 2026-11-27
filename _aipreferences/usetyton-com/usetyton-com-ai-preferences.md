---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for what you approve, including an action your AI agent takes with the permissions you gave it.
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
    llms_txt_url: https://usetyton.com/llms.txt
    x-probed: https://usetyton.com
  train_ai:
    stance: prohibited
    text: We do not use your tracking events or your Google account data to train a general AI model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: usetyton-com
provenance_date: '2026-11-10'
provider_name: usetyton-com
provider_slug: usetyton-com
slug: usetyton-com-ai-preferences
source_date: '2026-11-10'
source_filename: usetyton-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://usetyton.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: usetyton-com\naid: usetyton-com\nurl: https://usetyton.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your tracking events or your Google account data to train a general AI model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You are responsible for what you approve, including an action your AI agent takes with the permissions you\n    gave it.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://usetyton.com/llms.txt\n  x-probed: https://usetyton.com\n"
source_yaml_url: https://artifacts.apis.io/usetyton-com/ai-preferences/usetyton-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from usetyton-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Meta Pixel
- Conversions API
- Marketing
- Automation
---
