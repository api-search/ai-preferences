---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: we monitor for and ban the use of automated bots, emulators, scripts, autoclickers
  agent_onboarding:
    stance: prohibited
    text: you are a human (as oppose to bots and/or AI) and not accessing the Services to engage in fraudulent activity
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
    x-probed: https://www.mistplay.com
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
name: Mistplay
provenance_date: '2026-11-10'
provider_name: Mistplay
provider_slug: mistplay
slug: mistplay-ai-preferences
source_date: '2026-11-10'
source_filename: mistplay-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mistplay.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mistplay\naid: mistplay\nurl: https://www.mistplay.com/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: you are a human (as oppose to bots and/or AI) and not accessing the Services to engage in fraudulent activity\nagent_actions:\n  stance: prohibited\n  text: we monitor for and ban the use of automated bots, emulators, scripts, autoclickers\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.mistplay.com\n"
source_yaml_url: https://artifacts.apis.io/mistplay/ai-preferences/mistplay-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Mistplay's own page on 2026-11-10.
synthetic: false
tags:
- Gaming
- Rewards
- Mobile
- Gift Cards
- Company
---
