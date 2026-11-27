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
    llms_txt_url: null
    x-probed: https://www.butlr.com
  train_ai:
    stance: allowed
    text: develop and improve the Products and Services, including but not limited to, Butlr's sensing models, algorithms, and analytics
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Butlr
provenance_date: '2026-11-09'
provider_name: Butlr
provider_slug: butlr
slug: butlr-ai-preferences
source_date: '2026-11-09'
source_filename: butlr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.butlr.com/legal/tc
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Butlr\naid: butlr\nurl: https://www.butlr.com/legal/tc\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: develop and improve the Products and Services, including but not limited to, Butlr's sensing models, algorithms,\n    and analytics\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://www.butlr.com\n"
source_yaml_url: https://artifacts.apis.io/butlr/ai-preferences/butlr-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Butlr's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Sensors
- Occupancy
- People Sensing
- Smart Buildings
- Spatial Intelligence
- IoT
- GraphQL
- Webhook
- Real Estate
---
