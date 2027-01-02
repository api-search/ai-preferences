---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Jarvie may act right away, or check with you first when a request is unclear, sensitive, or hard to undo.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: When Jarvie buys or books something for you, including with payment methods saved in an account it signs in to, you're the buyer.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://heyjarvie.com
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
name: Jarvie
provenance_date: '2026-11-09'
provider_name: Jarvie
provider_slug: jarvie
slug: jarvie-ai-preferences
source_date: '2026-11-09'
source_filename: jarvie-ai-preferences.yml
source_heading: AI Preferences
source_page: https://heyjarvie.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Jarvie\naid: jarvie\nurl: https://heyjarvie.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Jarvie may act right away, or check with you first when a request is unclear, sensitive, or hard to undo.\nagent_purchases:\n  stance: conditional\n  text: When Jarvie buys or books something for you, including with payment methods saved in an account it signs\n    in to, you're the buyer.\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://heyjarvie.com\n"
source_yaml_url: https://artifacts.apis.io/jarvie/ai-preferences/jarvie-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from Jarvie's own page on 2026-11-09.
synthetic: false
tags:
- Company
- AI Assistant
- Messaging
- I Message
- SMS
- Group Chat
- Productivity
- Consumer
- Chatbots
---
