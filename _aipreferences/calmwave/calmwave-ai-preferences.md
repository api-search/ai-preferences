---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated tool (e.g., robots, spiders) to use the Site or store, copy, modify, distribute, or resell any Site Content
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
    x-probed: https://calmwave.com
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
name: CalmWave
provenance_date: '2026-11-09'
provider_name: CalmWave
provider_slug: calmwave
slug: calmwave-ai-preferences
source_date: '2026-11-09'
source_filename: calmwave-ai-preferences.yml
source_heading: AI Preferences
source_page: https://calmwave.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CalmWave\naid: calmwave\nurl: https://calmwave.com/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated tool (e.g., robots, spiders) to use the Site or store, copy, modify, distribute, or resell\n    any Site Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://calmwave.com\n"
source_yaml_url: https://artifacts.apis.io/calmwave/ai-preferences/calmwave-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from CalmWave's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Healthcare
- Data Platform
- Patient Safety
- Real-Time Analytics
---
