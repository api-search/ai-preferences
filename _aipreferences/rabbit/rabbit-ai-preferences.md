---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: make automated requests or take actions against third parties at abusive scale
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
    x-probed: https://www.rabbit.tech
  train_ai:
    stance: conditional
    text: this license includes the use of Input and Output to train, fine-tune, and improve our models, where you have not opted out of such use in OS3 settings (“help improve rabbit’s models”)
  train_genai:
    stance: conditional
    text: this license includes the use of Input and Output to train, fine-tune, and improve our models, where you have not opted out of such use in OS3 settings (“help improve rabbit’s models”)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Rabbit
provenance_date: '2026-11-10'
provider_name: Rabbit
provider_slug: rabbit
slug: rabbit-ai-preferences
source_date: '2026-11-10'
source_filename: rabbit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rabbit.tech/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rabbit\naid: rabbit\nurl: https://www.rabbit.tech/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: this license includes the use of Input and Output to train, fine-tune, and improve our models, where you\n    have not opted out of such use in OS3 settings (“help improve rabbit’s models”)\ntrain_genai:\n  stance: conditional\n  text: this license includes the use of Input and Output to train, fine-tune, and improve our models, where you\n    have not opted out of such use in OS3 settings (“help improve rabbit’s models”)\nai_use:\n  stance: unstated\n  text:\
  \ null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: make automated requests or take actions against third parties at abusive scale\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.rabbit.tech\n"
source_yaml_url: https://artifacts.apis.io/rabbit/ai-preferences/rabbit-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Rabbit's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Consumer Hardware
- AI Devices
- Large Action Model
- Voice Assistant
- Automation
---
