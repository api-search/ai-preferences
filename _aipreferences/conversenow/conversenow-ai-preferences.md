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
    x-probed: https://conversenow.ai
  train_ai:
    stance: prohibited
    text: use the Platform for third-party training, commercial time-sharing, rental, or service bureau use, or outsourcing for any third parties
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ConverseNow
provenance_date: '2026-11-09'
provider_name: ConverseNow
provider_slug: conversenow
slug: conversenow-ai-preferences
source_date: '2026-11-09'
source_filename: conversenow-ai-preferences.yml
source_heading: AI Preferences
source_page: https://conversenow.ai/terms-and-conditions.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ConverseNow\naid: conversenow\nurl: https://conversenow.ai/terms-and-conditions.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Platform for third-party training, commercial time-sharing, rental, or service bureau use, or outsourcing\n    for any third parties\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://conversenow.ai\n"
source_yaml_url: https://artifacts.apis.io/conversenow/ai-preferences/conversenow-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from ConverseNow's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Voice AI
- Conversational AI
- Restaurant
- Point-of-Sale
- Ordering
- Drive-Thru
- Speech Recognition
- Artificial Intelligence
- Food Service
---
