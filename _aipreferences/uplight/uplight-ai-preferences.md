---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (m) use any spider, robot, retrieval application, or any other device to retrieve any portion of the Services
  agent_onboarding:
    stance: prohibited
    text: (f) create Accounts by automated means or under fraudulent or false pretenses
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
    x-probed: https://uplight.com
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
name: Uplight
provenance_date: '2026-11-10'
provider_name: Uplight
provider_slug: uplight
slug: uplight-ai-preferences
source_date: '2026-11-10'
source_filename: uplight-ai-preferences.yml
source_heading: AI Preferences
source_page: https://uplight.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Uplight\naid: uplight\nurl: https://uplight.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: (f) create Accounts by automated means or under fraudulent or false pretenses\nagent_actions:\n  stance: prohibited\n  text: (m) use any spider, robot, retrieval application, or any other device to retrieve any portion of the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://uplight.com\n"
source_yaml_url: https://artifacts.apis.io/uplight/ai-preferences/uplight-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Uplight's own page on 2026-11-10.
synthetic: false
tags:
- Energy
- United States
- Utilities
- Electricity
- Gas
- Demand Response
- DER
- Grid
- Virtual Power Plant
- DERMS
- Energy Efficiency
- Customer Engagement
---
