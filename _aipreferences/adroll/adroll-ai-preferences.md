---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Company will not use the NextRoll APIs in any manner that adversely impacts the stability of NextRoll's servers or adversely impacts the behavior of other applications using the NextRoll APIs.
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
    llms_txt_url: https://www.adroll.com/llms.txt
    x-probed: https://www.adroll.com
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
name: AdRoll
provenance_date: '2026-11-09'
provider_name: AdRoll
provider_slug: adroll
slug: adroll-ai-preferences
source_date: '2026-11-09'
source_filename: adroll-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nextroll.com/terms/api
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AdRoll\naid: adroll\nurl: https://www.nextroll.com/terms/api\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Company will not use the NextRoll APIs in any manner that adversely impacts the stability of NextRoll's\n    servers or adversely impacts the behavior of other applications using the NextRoll APIs.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.adroll.com/llms.txt\n  x-probed: https://www.adroll.com\n"
source_yaml_url: https://artifacts.apis.io/adroll/ai-preferences/adroll-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AdRoll's own page on 2026-11-09.
synthetic: false
tags:
- Advertising
- Display Advertising
- Retargeting
- Marketing
- AdTech
- Programmatic
---
