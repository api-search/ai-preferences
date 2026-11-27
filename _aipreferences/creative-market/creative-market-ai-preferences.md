---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Using any automated system, including without limitation "robots," "spiders," "offline readers," etc., to access the Website or any Services in a manner that sends more request messages to the Creative Market servers than a human can reasonably produce in the same period of time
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
    x-probed: https://creativemarket.com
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
name: Creative Market
provenance_date: '2026-11-09'
provider_name: Creative Market
provider_slug: creative-market
slug: creative-market-ai-preferences
source_date: '2026-11-09'
source_filename: creative-market-ai-preferences.yml
source_heading: AI Preferences
source_page: https://creativemarket.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Creative Market\naid: creative-market\nurl: https://creativemarket.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Using any automated system, including without limitation \"robots,\" \"spiders,\" \"offline readers,\" etc., to\n    access the Website or any Services in a manner that sends more request messages to the Creative Market servers\n    than a human can reasonably\
  \ produce in the same period of time\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://creativemarket.com\n"
source_yaml_url: https://artifacts.apis.io/creative-market/ai-preferences/creative-market-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Creative Market's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Marketplace
- Design
- Creative Assets
- Fonts
- Graphics
- Templates
- E-Commerce
- Digital Goods
---
