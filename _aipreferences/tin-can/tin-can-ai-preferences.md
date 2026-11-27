---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use any data mining, robots, or similar data gathering or extraction methods designed to scrape or extract data from our Products or Services except in accordance with instructions contained in our robot.txt file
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
    llms_txt_url: https://tincan.kids/llms.txt
    x-probed: https://tincan.kids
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
name: Tin Can
provenance_date: '2026-11-10'
provider_name: Tin Can
provider_slug: tin-can
slug: tin-can-ai-preferences
source_date: '2026-11-10'
source_filename: tin-can-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tincan.kids/policies/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tin Can\naid: tin-can\nurl: https://tincan.kids/policies/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use any data mining, robots, or similar data gathering or extraction methods designed to scrape or extract\n    data from our Products or Services except in accordance with instructions contained in our robot.txt file\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://tincan.kids/llms.txt\n  x-probed: https://tincan.kids\n"
source_yaml_url: https://artifacts.apis.io/tin-can/ai-preferences/tin-can-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Tin Can's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Hardware
- Telecommunications
- Voice
- Kids
- Phone
---
