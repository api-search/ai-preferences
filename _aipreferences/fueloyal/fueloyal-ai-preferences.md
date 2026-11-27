---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: collect users' content or information, or otherwise access the Applications, using automated means (such as harvesting bots, robots, spiders, or scrapers) without our permission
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
    llms_txt_url: null
    x-probed: https://fueloyal.com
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
name: Fueloyal
provenance_date: '2026-11-09'
provider_name: Fueloyal
provider_slug: fueloyal
slug: fueloyal-ai-preferences
source_date: '2026-11-09'
source_filename: fueloyal-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.fueloyal.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fueloyal\naid: fueloyal\nurl: https://www.fueloyal.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: collect users' content or information, or otherwise access the Applications, using automated means (such\n    as harvesting bots, robots, spiders, or scrapers) without our permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://fueloyal.com\n"
source_yaml_url: https://artifacts.apis.io/fueloyal/ai-preferences/fueloyal-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Fueloyal's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fleet Management
- Connected Vehicles
- IoT
- Automotive
- Fuel Management
- Telematics
- Predictive Maintenance
- Electric Vehicles
---
