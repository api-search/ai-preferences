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
    text: We provide artificial intelligence based Services that enable the Customers to design, create and deploy functional mobile applications
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://bilt.me/llms.txt
    x-probed: https://bilt.me
  train_ai:
    stance: conditional
    text: You may opt out of the use of your Customer Content for training at any time in your account settings; opt-out applies to future training only.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Bilt
provenance_date: '2026-11-09'
provider_name: Bilt
provider_slug: bilt-me
slug: bilt-me-ai-preferences
source_date: '2026-11-09'
source_filename: bilt-me-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bilt.me/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bilt\naid: bilt-me\nurl: https://bilt.me/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You may opt out of the use of your Customer Content for training at any time in your account settings; opt-out\n    applies to future training only.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We provide artificial intelligence based Services that enable the Customers to design, create and deploy\n    functional mobile applications\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bilt.me/llms.txt\n  x-probed: https://bilt.me\n"
source_yaml_url: https://artifacts.apis.io/bilt-me/ai-preferences/bilt-me-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Bilt's own page on 2026-11-09.
synthetic: false
tags:
- Mobile
- Artificial Intelligence
- No-Code
- App Builder
- Estonia
---
