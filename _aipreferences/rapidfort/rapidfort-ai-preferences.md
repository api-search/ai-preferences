---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Platform for any purpose, including, without limitation, data mining, or monitoring or copying any of the material on the Platform.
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
    content_signals: true
    llms_txt_url: https://www.rapidfort.com/llms.txt
    x-probed: https://www.rapidfort.com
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
name: RapidFort
provenance_date: '2026-11-10'
provider_name: RapidFort
provider_slug: rapidfort
slug: rapidfort-ai-preferences
source_date: '2026-11-10'
source_filename: rapidfort-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rapidfort.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RapidFort\naid: rapidfort\nurl: https://www.rapidfort.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access the Platform for any purpose,\n    including, without limitation, data mining, or monitoring or copying any of the material on the Platform.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.rapidfort.com/llms.txt\n  x-probed: https://www.rapidfort.com\n"
source_yaml_url: https://artifacts.apis.io/rapidfort/ai-preferences/rapidfort-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from RapidFort's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- Container Security
- Software Supply Chain
- Vulnerability Management
- DevSecOps
- Compliance
- Containers
---
