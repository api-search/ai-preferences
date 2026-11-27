---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You will not use automated means to scrape or extract data from the Service except via interfaces we expressly provide for that purpose.
  agent_onboarding:
    stance: prohibited
    text: you may not create an account using automated means or under a false identity
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Our use of Your Content for intelligence and AI features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://zenith.hosting/llms.txt
    x-probed: https://zenith.hosting
  train_ai:
    stance: conditional
    text: our commitment not to train AI models on the private content of Your Content, are described in our Privacy Policy
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Zenith Hosting
provenance_date: '2026-11-10'
provider_name: Zenith Hosting
provider_slug: zenith-hosting
slug: zenith-hosting-ai-preferences
source_date: '2026-11-10'
source_filename: zenith-hosting-ai-preferences.yml
source_heading: AI Preferences
source_page: https://zenith.hosting/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Zenith Hosting\naid: zenith-hosting\nurl: https://zenith.hosting/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: our commitment not to train AI models on the private content of Your Content, are described in our Privacy\n    Policy\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Our use of Your Content for intelligence and AI features\nagent_onboarding:\n  stance: prohibited\n  text: you may not create an account using automated means or under a false identity\nagent_actions:\n  stance: conditional\n  text: You will not use automated means to\
  \ scrape or extract data from the Service except via interfaces we expressly\n    provide for that purpose.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://zenith.hosting/llms.txt\n  x-probed: https://zenith.hosting\n"
source_yaml_url: https://artifacts.apis.io/zenith-hosting/ai-preferences/zenith-hosting-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Zenith Hosting's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Hosting
- Cloud
- Software-as-a-Service
- Application
---
