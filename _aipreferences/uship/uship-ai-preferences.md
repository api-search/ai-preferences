---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: any use of data mining, robots, or similar data gathering and extraction tools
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
    llms_txt_url: https://www.uship.com/llms.txt
    x-probed: https://www.uship.com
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
name: uShip
provenance_date: '2026-11-10'
provider_name: uShip
provider_slug: uship
slug: uship-ai-preferences
source_date: '2026-11-10'
source_filename: uship-ai-preferences.yml
source_heading: AI Preferences
source_page: https://help.uship.com/hc/en-us/articles/360008771433-User-Agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: uShip\naid: uship\nurl: https://help.uship.com/hc/en-us/articles/360008771433-User-Agreement\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: any use of data mining, robots, or similar data gathering and extraction tools\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.uship.com/llms.txt\n\
  \  x-probed: https://www.uship.com\n"
source_yaml_url: https://artifacts.apis.io/uship/ai-preferences/uship-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from uShip's own page on 2026-11-10.
synthetic: false
tags:
- Shipping
- Logistics
- Freight
- Marketplace
- Transportation
- Auto Transport
- Ltl Freight
- Last Mile Delivery
- Shipment Tracking
- E-Commerce
- Supply Chain
- Rate Quotes
---
