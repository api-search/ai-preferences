---
claim_count: 2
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
    stance: allowed
    text: including AI features used or enabled by Customer
  signals:
    ai_txt_url: https://sightcall.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://sightcall.com/llms.txt
    x-probed: https://sightcall.com
  train_ai:
    stance: conditional
    text: SightCall will not use Customer Content to train or improve artificial intelligence or machine learning models unless Customer expressly opts in.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SightCall
provenance_date: '2026-11-10'
provider_name: SightCall
provider_slug: sightcall
slug: sightcall-ai-preferences
source_date: '2026-11-10'
source_filename: sightcall-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sightcall.com/terms-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SightCall\naid: sightcall\nurl: https://sightcall.com/terms-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: SightCall will not use Customer Content to train or improve artificial intelligence or machine learning\n    models unless Customer expressly opts in.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: including AI features used or enabled by Customer\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: https://sightcall.com/ai.txt\n  llms_txt_url: https://sightcall.com/llms.txt\n  x-probed: https://sightcall.com\n"
source_yaml_url: https://artifacts.apis.io/sightcall/ai-preferences/sightcall-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from SightCall's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Video
- WebRTC
- Remote Support
- Field Service Management
- Augmented Reality
- Computer Vision
- Customer Service
- Insurance
- Telehealth
- Communications
---
