---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: use any manual process or automated device to monitor or copy any content made available on or through our Services for any unauthorized purpose except as permitted by this section
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: we may use generative artificial intelligence services in connection with your use of the Services.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.wheel.com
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
name: Wheel
provenance_date: '2026-11-10'
provider_name: Wheel
provider_slug: wheel
slug: wheel-ai-preferences
source_date: '2026-11-10'
source_filename: wheel-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.wheel.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wheel\naid: wheel\nurl: https://www.wheel.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: we may use generative artificial intelligence services in connection with your use of the Services.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: use any manual process or automated device to monitor or copy any content made available on or through our\n    Services for any unauthorized purpose except as permitted by this section\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.wheel.com\n"
source_yaml_url: https://artifacts.apis.io/wheel/ai-preferences/wheel-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Wheel's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Telehealth
- Virtual Care
- Digital Health
- Clinician Network
- Care Enablement
- HIPAA
---
