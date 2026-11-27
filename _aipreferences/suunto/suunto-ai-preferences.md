---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or take part (directly or indirectly) in the use of any unauthorized third-party software designed to access, modify or interfere with the Service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Suunto´s AI based Services are provided as tools to assist You with Your inquiries and needs.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.suunto.com
  train_ai:
    stance: conditional
    text: The data processed by an AI based Service is used solely for the purpose of providing the Service and for improving the AI based Service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Suunto
provenance_date: '2026-11-10'
provider_name: Suunto
provider_slug: suunto
slug: suunto-ai-preferences
source_date: '2026-11-10'
source_filename: suunto-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.suunto.com/Terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Suunto\naid: suunto\nurl: https://www.suunto.com/Terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: The data processed by an AI based Service is used solely for the purpose of providing the Service and for\n    improving the AI based Service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Suunto´s AI based Services are provided as tools to assist You with Your inquiries and needs.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or take part (directly or indirectly) in the use of any\
  \ unauthorized third-party software designed to\n    access, modify or interfere with the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.suunto.com\n"
source_yaml_url: https://artifacts.apis.io/suunto/ai-preferences/suunto-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Suunto's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Sports
- Wearables
- Outdoor
- Navigation
---
