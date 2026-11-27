---
claim_count: 1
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
    stance: conditional
    text: You may use Ask Mat for your personal and non-commercial purposes only.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.carwow.co.uk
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
name: Carwow
provenance_date: '2026-11-09'
provider_name: Carwow
provider_slug: carwow
slug: carwow-ai-preferences
source_date: '2026-11-09'
source_filename: carwow-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.carwow.co.uk/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Carwow\naid: carwow\nurl: https://www.carwow.co.uk/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may use Ask Mat for your personal and non-commercial purposes only.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.carwow.co.uk\n"
source_yaml_url: https://artifacts.apis.io/carwow/ai-preferences/carwow-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Carwow's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Automotive
- Marketplace
- Car Buying
- Car Selling
- Leasing
- Electric Vehicles
- United Kingdom
---
