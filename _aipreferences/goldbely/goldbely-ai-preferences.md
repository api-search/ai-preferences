---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You agree that you will not use any robot, spider, scraper or other automated means to access the Service for any purpose without Goldbelly’s prior express written permission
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
    x-probed: https://www.goldbelly.com
  train_ai:
    stance: allowed
    text: to develop and improve the Service and other Goldbelly offerings, including use in connection with training models and algorithms
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Goldbelly
provenance_date: '2026-11-09'
provider_name: Goldbelly
provider_slug: goldbely
slug: goldbely-ai-preferences
source_date: '2026-11-09'
source_filename: goldbely-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.goldbelly.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Goldbelly\naid: goldbely\nurl: https://www.goldbelly.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: to develop and improve the Service and other Goldbelly offerings, including use in connection with training\n    models and algorithms\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You agree that you will not use any robot, spider, scraper or other automated means to access the Service\n    for any purpose\
  \ without Goldbelly’s prior express written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.goldbelly.com\n"
source_yaml_url: https://artifacts.apis.io/goldbely/ai-preferences/goldbely-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Goldbelly's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Food and Beverage
- E-Commerce
- Marketplace
- Gourmet Food
- Gifting
- Food Delivery
- Consumer
---
