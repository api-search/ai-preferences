---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider or other automatic device, process or means to access the Services for any purpose, including monitoring or copying any of the Content or other material on the Services.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You acknowledge and consent to our use of AI to support service delivery and understand that any information provided through AI-Enabled Services may not always be accurate and error free.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.pomelocare.com/llms.txt
    x-probed: https://www.pomelocare.com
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
name: Pomelo Care
provenance_date: '2026-11-10'
provider_name: Pomelo Care
provider_slug: pomelo-care
slug: pomelo-care-ai-preferences
source_date: '2026-11-10'
source_filename: pomelo-care-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pomelocare.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pomelo Care\naid: pomelo-care\nurl: https://www.pomelocare.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You acknowledge and consent to our use of AI to support service delivery and understand that any information\n    provided through AI-Enabled Services may not always be accurate and error free.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider or other automatic device, process or means to access the\
  \ Services for any purpose,\n    including monitoring or copying any of the Content or other material on the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.pomelocare.com/llms.txt\n  x-probed: https://www.pomelocare.com\n"
source_yaml_url: https://artifacts.apis.io/pomelo-care/ai-preferences/pomelo-care-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Pomelo Care's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Telehealth
- Maternity
- Pediatrics
- Women's Health
- Virtual Care
- Value-Based Care
- Digital Health
---
