---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Services through automated or non-human means, whether through a bot, script, or otherwise, except through (a) assistive technologies used for accessibility purposes, (b) authorized API access by business partners pursuant to a separate written agreement, or (c) standard search engine indexing
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://aidenauto.com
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
name: Aiden Auto
provenance_date: '2026-11-09'
provider_name: Aiden Auto
provider_slug: aiden-auto
slug: aiden-auto-ai-preferences
source_date: '2026-11-09'
source_filename: aiden-auto-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aidenauto.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aiden Auto\naid: aiden-auto\nurl: https://aidenauto.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: you will not access the Services through automated or non-human means, whether through a bot, script, or\n    otherwise, except through (a) assistive technologies used for accessibility purposes, (b) authorized\
  \ API access\n    by business partners pursuant to a separate written agreement, or (c) standard search engine indexing\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aidenauto.com\n"
source_yaml_url: https://artifacts.apis.io/aiden-auto/ai-preferences/aiden-auto-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Aiden Auto's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Automotive
- Connected Vehicles
- Mobility
- Telematics
- Android Automotive
- Fleet Management
- Vehicle Data
- In-Vehicle Payments
- Consent Management
---
