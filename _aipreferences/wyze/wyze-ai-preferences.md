---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any data mining, robots or similar data-gathering or extraction methods designed to scrape or extract data from our Products or Services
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
    llms_txt_url: https://www.wyze.com/llms.txt
    x-probed: https://www.wyze.com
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
name: Wyze
provenance_date: '2026-11-10'
provider_name: Wyze
provider_slug: wyze
slug: wyze-ai-preferences
source_date: '2026-11-10'
source_filename: wyze-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.wyze.com/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wyze\naid: wyze\nurl: https://www.wyze.com/policies/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any data mining, robots or similar data-gathering or extraction methods designed to scrape or extract\n    data from our Products or Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.wyze.com/llms.txt\n  x-probed: https://www.wyze.com\n"
source_yaml_url: https://artifacts.apis.io/wyze/ai-preferences/wyze-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Wyze's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Smart Home
- IoT
- Home Security
- Camera
- Consumer Electronics
- Home Automation
- Video
- Sensors
- Commerce
---
