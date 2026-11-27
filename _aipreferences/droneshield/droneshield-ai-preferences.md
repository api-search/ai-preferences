---
claim_count: 2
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
    x-probed: https://www.droneshield.com
  train_ai:
    stance: prohibited
    text: nor use any Confidential Information to train any Large Language Model
  train_genai:
    stance: prohibited
    text: not provide any Confidential Information to any Large Language Model, nor use any Confidential Information to train any Large Language Model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: DroneShield
provenance_date: '2026-11-09'
provider_name: DroneShield
provider_slug: droneshield
slug: droneshield-ai-preferences
source_date: '2026-11-09'
source_filename: droneshield-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.droneshield.com/terms-of-access
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DroneShield\naid: droneshield\nurl: https://www.droneshield.com/terms-of-access\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: nor use any Confidential Information to train any Large Language Model\ntrain_genai:\n  stance: prohibited\n  text: not provide any Confidential Information to any Large Language Model, nor use any Confidential Information\n    to train any Large Language Model\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.droneshield.com\n"
source_yaml_url: https://artifacts.apis.io/droneshield/ai-preferences/droneshield-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from DroneShield's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Counter-Drone
- Defense
- Drones
- Artificial Intelligence
- Security
- ASX Listed
---
