---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use any data mining, robots, scraping or similar data gathering or extraction methods in connection with your use of the Services unless provided by us as part of the Services.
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
    x-probed: https://www.cafepress.com
  train_ai:
    stance: conditional
    text: train artificial intelligence on, and otherwise use and exploit Your Content for the purpose of providing the Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CafePress
provenance_date: '2026-11-09'
provider_name: CafePress
provider_slug: cafepress
slug: cafepress-ai-preferences
source_date: '2026-11-09'
source_filename: cafepress-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cafepress.com/p/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CafePress\naid: cafepress\nurl: https://www.cafepress.com/p/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: train artificial intelligence on, and otherwise use and exploit Your Content for the purpose of providing\n    the Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use any data mining, robots, scraping or similar data gathering or extraction methods in connection\n    with your use of\
  \ the Services unless provided by us as part of the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.cafepress.com\n"
source_yaml_url: https://artifacts.apis.io/cafepress/ai-preferences/cafepress-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from CafePress's own page on 2026-11-09.
synthetic: false
tags:
- Company
- E-Commerce
- Print on Demand
- Custom Merchandise
- Online Marketplace
---
