---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Your Authorizations permit Odessia, including its Bots, to take Actions responsive to your instructions, subject to any applicable permissions and limits you set.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Before a purchase, we will obtain your approval of the item or service, provider, total amount and currency
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://odessia.com
  train_ai:
    stance: conditional
    text: We may in the future use conversations and other eligible information, including information derived from them, to develop, evaluate and train AI models, where permitted by applicable law, our agreements with service providers and our Privacy Policy
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Odessia
provenance_date: '2026-11-10'
provider_name: Odessia
provider_slug: odessia
slug: odessia-ai-preferences
source_date: '2026-11-10'
source_filename: odessia-ai-preferences.yml
source_heading: AI Preferences
source_page: https://odessia.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Odessia\naid: odessia\nurl: https://odessia.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: We may in the future use conversations and other eligible information, including information derived from\n    them, to develop, evaluate and train AI models, where permitted by applicable law, our agreements with service\n    providers and our Privacy Policy\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Your Authorizations\
  \ permit Odessia, including its Bots, to take Actions responsive to your instructions,\n    subject to any applicable permissions and limits you set.\nagent_purchases:\n  stance: conditional\n  text: Before a purchase, we will obtain your approval of the item or service, provider, total amount and currency\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://odessia.com\n"
source_yaml_url: https://artifacts.apis.io/odessia/ai-preferences/odessia-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Odessia's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Travel
- Artificial Intelligence
- Concierge
- Booking
---
