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
    llms_txt_url: null
    x-probed: https://sent.dm
  train_ai:
    stance: conditional
    text: Sent may monitor Subscriber's, and its Authorized Users', use of the Services and use or exploit User Content in an aggregate or anonymous manner
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sent
provenance_date: '2026-11-10'
provider_name: Sent
provider_slug: sent
slug: sent-ai-preferences
source_date: '2026-11-10'
source_filename: sent-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.sent.dm/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sent\naid: sent\nurl: https://www.sent.dm/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Sent may monitor Subscriber's, and its Authorized Users', use of the Services and use or exploit User Content\n    in an aggregate or anonymous manner\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://sent.dm\n"
source_yaml_url: https://artifacts.apis.io/sent/ai-preferences/sent-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Sent's own page on 2026-11-10.
synthetic: false
tags:
- SMS
- WhatsApp
- RCS
- Messaging API
- Communications
- Developer Platform
- Authentication
- Order Notifications
---
