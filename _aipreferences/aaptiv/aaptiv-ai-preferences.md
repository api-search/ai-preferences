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
    x-probed: https://aaptiv.com
  train_ai:
    stance: allowed
    text: Aaptiv and its third-party providers may also use your input and User Content to improve the Service, the AI Tools, or the third-party’s services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Aaptiv
provenance_date: '2026-11-09'
provider_name: Aaptiv
provider_slug: aaptiv
slug: aaptiv-ai-preferences
source_date: '2026-11-09'
source_filename: aaptiv-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aaptiv.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aaptiv\naid: aaptiv\nurl: https://aaptiv.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Aaptiv and its third-party providers may also use your input and User Content to improve the Service, the\n    AI Tools, or the third-party’s services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://aaptiv.com\n"
source_yaml_url: https://artifacts.apis.io/aaptiv/ai-preferences/aaptiv-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Aaptiv's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Fitness
- Wellness
- Health
- Mobile
- AI Coaching
---
