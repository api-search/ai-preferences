---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Das Parsen und automatische Auslesen von Daten auf der Webseite https://scondoo.de und in der scondoo App ist nicht erlaubt.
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
    x-probed: https://scondoo.de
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
name: Scondoo
provenance_date: '2026-11-10'
provider_name: Scondoo
provider_slug: scondoo
slug: scondoo-ai-preferences
source_date: '2026-11-10'
source_filename: scondoo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://scondoo.de/nutzungsbedingungen
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Scondoo\naid: scondoo\nurl: https://scondoo.de/nutzungsbedingungen\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Das Parsen und automatische Auslesen von Daten auf der Webseite https://scondoo.de und in der scondoo App\n    ist nicht erlaubt.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n\
  \  x-probed: https://scondoo.de\n"
source_yaml_url: https://artifacts.apis.io/scondoo/ai-preferences/scondoo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Scondoo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Cashback
- Coupons
- Retail
- Consumer
- Mobile App
- Germany
- Shopping
---
