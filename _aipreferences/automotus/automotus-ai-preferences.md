---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: engaging in any automated use of the system, such as using any data mining, robots or similar data gathering and extraction tools
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses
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
    llms_txt_url: https://www.automotus.ai/llms.txt
    x-probed: https://www.automotus.ai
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
name: Automotus
provenance_date: '2026-11-09'
provider_name: Automotus
provider_slug: automotus
slug: automotus-ai-preferences
source_date: '2026-11-09'
source_filename: automotus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.automotus.ai/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Automotus\naid: automotus\nurl: https://www.automotus.ai/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: engaging in any automated use of the system, such as using any data mining, robots or similar data gathering\n    and extraction tools\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.automotus.ai/llms.txt\n  x-probed: https://www.automotus.ai\n"
source_yaml_url: https://artifacts.apis.io/automotus/ai-preferences/automotus-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Automotus's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Smart Cities
- Urban Mobility
- Curb Management
- Computer Vision
- Transportation
- Parking
- Enforcement
---
