---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access the Services through unauthorized automated means without its consent;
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
    x-probed: https://zapia.com
  train_ai:
    stance: conditional
    text: provided that such analysis and processing is carried out in an anonymized or pseudonymize manner and in a way that does not allow the User to be identified
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Zapia
provenance_date: '2026-11-10'
provider_name: Zapia
provider_slug: zapia
slug: zapia-ai-preferences
source_date: '2026-11-10'
source_filename: zapia-ai-preferences.yml
source_heading: AI Preferences
source_page: https://zapia.com/terminos?lang=en
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zapia\naid: zapia\nurl: https://zapia.com/terminos?lang=en\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: provided that such analysis and processing is carried out in an anonymized or pseudonymize manner and in\n    a way that does not allow the User to be identified\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access the Services through unauthorized automated means without its consent;\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://zapia.com\n"
source_yaml_url: https://artifacts.apis.io/zapia/ai-preferences/zapia-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Zapia's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Assistant
- Conversational AI
- WhatsApp
- Consumer
- Latin America
- Messaging
---
