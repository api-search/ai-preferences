---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any data mining, robots or similar data gathering or extraction methods designed to scrape or extract data from our Services;
  agent_onboarding:
    stance: prohibited
    text: You may not create more than one Meross account.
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
    x-probed: https://meross.com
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
name: Meross
provenance_date: '2026-11-10'
provider_name: Meross
provider_slug: meross
slug: meross-ai-preferences
source_date: '2026-11-10'
source_filename: meross-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.meross.com/en-gc/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Meross\naid: meross\nurl: https://www.meross.com/en-gc/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You may not create more than one Meross account.\nagent_actions:\n  stance: prohibited\n  text: Use any data mining, robots or similar data gathering or extraction methods designed to scrape or extract\n    data from our Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://meross.com\n"
source_yaml_url: https://artifacts.apis.io/meross/ai-preferences/meross-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Meross's own page on 2026-11-10.
synthetic: false
tags:
- Smart Home
- IoT
- Automation
- Consumer
- Hardware
---
