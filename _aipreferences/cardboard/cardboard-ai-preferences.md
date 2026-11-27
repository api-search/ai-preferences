---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automated scripts or other technologies to collect information from or otherwise interact with the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Certain features of the Services are integrated with third-party AI technologies and APIs that are subject to these terms and any additional terms imposed by the providers of those technologies.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.cardboard.ai/llms.txt
    x-probed: https://usecardboard.com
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
name: Cardboard
provenance_date: '2026-11-09'
provider_name: Cardboard
provider_slug: cardboard
slug: cardboard-ai-preferences
source_date: '2026-11-09'
source_filename: cardboard-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cardboard.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cardboard\naid: cardboard\nurl: https://www.cardboard.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Certain features of the Services are integrated with third-party AI technologies and APIs that are subject\n    to these terms and any additional terms imposed by the providers of those technologies.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use automated scripts or other technologies to collect information from\
  \ or otherwise interact with the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.cardboard.ai/llms.txt\n  x-probed: https://usecardboard.com\n"
source_yaml_url: https://artifacts.apis.io/cardboard/ai-preferences/cardboard-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Cardboard's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Video Editing
- Artificial Intelligence
- Video
- Creative Tools
- Media
- Software-as-a-Service
- Browser-Based
- Y Combinator
---
