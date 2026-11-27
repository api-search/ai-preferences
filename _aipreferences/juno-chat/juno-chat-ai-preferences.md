---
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://junocompanion.com/llms.txt
    x-probed: https://junocompanion.com
  train_ai:
    stance: prohibited
    text: Our AI providers process your conversations under data-processing agreements that prohibit using your data to train their models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Juno Chat
provenance_date: '2026-11-09'
provider_name: Juno Chat
provider_slug: juno-chat
slug: juno-chat-ai-preferences
source_date: '2026-11-09'
source_filename: juno-chat-ai-preferences.yml
source_heading: AI Preferences
source_page: https://junocompanion.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Juno Chat\naid: juno-chat\nurl: https://junocompanion.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Our AI providers process your conversations under data-processing agreements that prohibit using your data\n    to train their models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://junocompanion.com/llms.txt\n\
  \  x-probed: https://junocompanion.com\n"
source_yaml_url: https://artifacts.apis.io/juno-chat/ai-preferences/juno-chat-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Juno Chat's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Digital Health
- Chronic Illness
- AI Health Assistant
- Symptom Tracking
- Consumer Health
- Mobile App
- Y Combinator
---
