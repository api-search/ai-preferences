---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'You may not use the Service to: - use any "deep-link", "page-scrape", "robot", "spider" or other automatic device, program, algorithm or methodology, or any manual process to access, acquire, copy or monitor any portion of the Services'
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://chatous.com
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
name: chatous
provenance_date: '2026-11-09'
provider_name: chatous
provider_slug: chatous
slug: chatous-ai-preferences
source_date: '2026-11-09'
source_filename: chatous-ai-preferences.yml
source_heading: AI Preferences
source_page: https://chatous.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: chatous\naid: chatous\nurl: https://chatous.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: 'You may not use the Service to: - use any \"deep-link\", \"page-scrape\", \"robot\", \"spider\" or other automatic\n    device, program, algorithm or methodology, or any manual process to access, acquire, copy or monitor any portion\n    of the Services'\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://chatous.com\n"
source_yaml_url: https://artifacts.apis.io/chatous/ai-preferences/chatous-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from chatous's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Messaging
- Chat
- Social
- Consumer
- Video Chat
- Mobile
---
