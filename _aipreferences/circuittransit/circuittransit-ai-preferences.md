---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: engaging in any automated use of the system, such as using any data mining, robots or similar data gathering and extraction tools except as may be the result of standard search engine or Internet browser usage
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
    llms_txt_url: null
    x-probed: https://www.ridecircuit.com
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
name: Circuittransit
provenance_date: '2026-11-09'
provider_name: Circuittransit
provider_slug: circuittransit
slug: circuittransit-ai-preferences
source_date: '2026-11-09'
source_filename: circuittransit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.ridecircuit.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Circuittransit\naid: circuittransit\nurl: https://www.ridecircuit.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: engaging in any automated use of the system, such as using any data mining, robots or similar data gathering\n    and extraction tools except as may be the result of standard search engine or Internet browser usage\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.ridecircuit.com\n"
source_yaml_url: https://artifacts.apis.io/circuittransit/ai-preferences/circuittransit-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Circuittransit's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Transportation
- Electric Vehicles
- On-demand Mobility
- Software-as-a-Service
---
