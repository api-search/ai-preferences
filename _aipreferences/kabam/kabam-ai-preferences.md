---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Create, use, offer, promote, advertise, develop, make available, and/or distribute any cheat, hack, exploit, mod, robot (or “bot”), spider, unauthorized script, unauthorized scraper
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
    x-probed: https://kabam.com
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
name: Kabam
provenance_date: '2026-11-09'
provider_name: Kabam
provider_slug: kabam
slug: kabam-ai-preferences
source_date: '2026-11-09'
source_filename: kabam-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kabam.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kabam\naid: kabam\nurl: https://kabam.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Create, use, offer, promote, advertise, develop, make available, and/or distribute any cheat, hack, exploit,\n    mod, robot (or “bot”), spider, unauthorized script, unauthorized scraper\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://kabam.com\n"
source_yaml_url: https://artifacts.apis.io/kabam/ai-preferences/kabam-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Kabam's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Gaming
- Mobile Games
- Video Games
- Entertainment
- Mobile
---
