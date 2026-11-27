---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (2) use any robot, spider or other automatic device, process or means to access the Service for any purpose, including monitoring or copying any of the material on the Service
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
    llms_txt_url: https://www.weekend.com/llms.txt
    x-probed: https://www.volleygames.com
  train_ai:
    stance: allowed
    text: including for purposes of training and refining artificial intelligence and machine learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Volley
provenance_date: '2026-11-10'
provider_name: Volley
provider_slug: volley
slug: volley-ai-preferences
source_date: '2026-11-10'
source_filename: volley-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.weekend.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Volley\naid: volley\nurl: https://www.weekend.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: including for purposes of training and refining artificial intelligence and machine learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (2) use any robot, spider or other automatic device, process or means to access the Service for any purpose,\n    including monitoring or copying any of the material on the Service\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.weekend.com/llms.txt\n  x-probed: https://www.volleygames.com\n"
source_yaml_url: https://artifacts.apis.io/volley/ai-preferences/volley-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Volley's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Voice
- Games
- Entertainment
- Smart Speaker
- Connected TV
- Artificial Intelligence
- Consumer
---
