---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc., to access the Site in a manner that sends more request messages to the Beyond Meat servers than a human can reasonably produce in the same period of time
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
    x-probed: https://www.beyondmeat.com
  train_ai:
    stance: prohibited
    text: you agree not to sell, license, rent, modify, distribute, copy, reproduce, transmit, publicly display, publicly perform, publish, adapt, edit or create derivative works from any Beyond Meat Content.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Beyond Meat
provenance_date: '2026-11-09'
provider_name: Beyond Meat
provider_slug: beyond-meat
slug: beyond-meat-ai-preferences
source_date: '2026-11-09'
source_filename: beyond-meat-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.beyondmeat.com/en-US/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Beyond Meat\naid: beyond-meat\nurl: https://www.beyondmeat.com/en-US/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: you agree not to sell, license, rent, modify, distribute, copy, reproduce, transmit, publicly display, publicly\n    perform, publish, adapt, edit or create derivative works from any Beyond Meat Content.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any automated system, including without limitation “robots,”\
  \ “spiders,” “offline readers,” etc., to\n    access the Site in a manner that sends more request messages to the Beyond Meat servers than a human can reasonably\n    produce in the same period of time\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.beyondmeat.com\n"
source_yaml_url: https://artifacts.apis.io/beyond-meat/ai-preferences/beyond-meat-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Beyond Meat's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Food
- Plant-Based
- Consumer Packaged Goods
- Sustainability
- Retail
- Food and Beverage
---
