---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by bots or any other automated methods are not permitted.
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
    x-probed: https://mero.co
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
name: Mero
provenance_date: '2026-11-10'
provider_name: Mero
provider_slug: mero
slug: mero-ai-preferences
source_date: '2026-11-10'
source_filename: mero-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mero.co/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mero\naid: mero\nurl: https://www.mero.co/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by bots or any other automated methods are not permitted.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://mero.co\n"
source_yaml_url: https://artifacts.apis.io/mero/ai-preferences/mero-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from Mero's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Cleaning
- Facilities Management
- Janitorial
- Building Operations
- IoT
- Sensors
- Software-as-a-Service
- Occupancy
---
