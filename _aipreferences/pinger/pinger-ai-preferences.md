---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'YOU WILL NOT, AND WILL NOT ALLOW A THIRD PARTY TO: (I) USE THE APPS OR SERVICES AS PART OF AUTOMATED PROCESSES OR SYSTEMS'
  agent_onboarding:
    stance: prohibited
    text: APPS AND SERVICES ARE FOR USE BY HUMAN OPERATORS FOR NORMAL USER ACTIVITY AND MAY NOT BE USED AS PART OF AUTOMATED OPERATIONS OR SYSTEMS.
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
    x-probed: https://www.pinger.com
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
name: Pinger
provenance_date: '2026-11-10'
provider_name: Pinger
provider_slug: pinger
slug: pinger-ai-preferences
source_date: '2026-11-10'
source_filename: pinger-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pinger.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pinger\naid: pinger\nurl: https://www.pinger.com/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: APPS AND SERVICES ARE FOR USE BY HUMAN OPERATORS FOR NORMAL USER ACTIVITY AND MAY NOT BE USED AS PART OF\n    AUTOMATED OPERATIONS OR SYSTEMS.\nagent_actions:\n  stance: prohibited\n  text: 'YOU WILL NOT, AND WILL NOT ALLOW A THIRD PARTY TO: (I) USE THE APPS OR SERVICES AS PART OF AUTOMATED PROCESSES\n    OR\
  \ SYSTEMS'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.pinger.com\n"
source_yaml_url: https://artifacts.apis.io/pinger/ai-preferences/pinger-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Pinger's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Communications
- Telecommunications
- Messaging
- SMS
- Voice
- Mobile App
- Phone Numbers
- Consumer Applications
- Small Business
---
