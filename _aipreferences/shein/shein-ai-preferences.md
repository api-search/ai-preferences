---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use our API Platform to scrape, collect, or harvest any data, information, or content, except as explicitly permitted by the Terms.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: The System is available only to users who have registered a developer account on our platform and who have passed our required identity and qualification verifications
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.shein.com/llms.txt
    x-probed: https://shein.com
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
name: SHEIN
provenance_date: '2026-11-10'
provider_name: SHEIN
provider_slug: shein
slug: shein-ai-preferences
source_date: '2026-11-10'
source_filename: shein-ai-preferences.yml
source_heading: AI Preferences
source_page: https://open.sheincorp.com/contract
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SHEIN\naid: shein\nurl: https://open.sheincorp.com/contract\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The System is available only to users who have registered a developer account on our platform and who have\n    passed our required identity and qualification verifications\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use our API Platform to scrape, collect, or harvest any data, information, or content, except as explicitly\n    permitted\
  \ by the Terms.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.shein.com/llms.txt\n  x-probed: https://shein.com\n"
source_yaml_url: https://artifacts.apis.io/shein/ai-preferences/shein-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from SHEIN's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- E-Commerce
- Retail
- Fashion
- Marketplace
- Fulfillment
- Logistics
- Open Platform
- Sellers
---
