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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.goalieip.com/llms.txt
    x-probed: https://www.goalieip.com
  train_ai:
    stance: conditional
    text: You may not use API data to train machine learning models for commercial redistribution without written permission.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: goalieip-com
provenance_date: '2026-11-09'
provider_name: goalieip-com
provider_slug: goalieip-com
slug: goalieip-com-ai-preferences
source_date: '2026-11-09'
source_filename: goalieip-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.goalieip.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: goalieip-com\naid: goalieip-com\nurl: https://www.goalieip.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You may not use API data to train machine learning models for commercial redistribution without written\n    permission.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.goalieip.com/llms.txt\n\
  \  x-probed: https://www.goalieip.com\n"
source_yaml_url: https://artifacts.apis.io/goalieip-com/ai-preferences/goalieip-com-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from goalieip-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Intellectual Property
- Trademarks
- Monitoring
---
