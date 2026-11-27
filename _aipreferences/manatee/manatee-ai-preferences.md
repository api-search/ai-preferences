---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider or other automatic device, process or means to access the website for any purpose, including monitoring or copying any of the material on the website;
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
    x-probed: https://getmanatee.com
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
name: Manatee
provenance_date: '2026-11-10'
provider_name: Manatee
provider_slug: manatee
slug: manatee-ai-preferences
source_date: '2026-11-10'
source_filename: manatee-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getmanatee.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Manatee\naid: manatee\nurl: https://www.getmanatee.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider or other automatic device, process or means to access the website for any purpose,\n    including monitoring or copying any of the material on the website;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://getmanatee.com\n"
source_yaml_url: https://artifacts.apis.io/manatee/ai-preferences/manatee-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Manatee's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Mental Health
- Telehealth
- Therapy
- Family Care
- Digital Health
---
