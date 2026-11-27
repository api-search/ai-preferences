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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.liveaware.io
  train_ai:
    stance: allowed
    text: for the purpose of training the analysis models used to provide the Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Live Aware Labs
provenance_date: '2026-11-09'
provider_name: Live Aware Labs
provider_slug: live-aware-labs
slug: live-aware-labs-ai-preferences
source_date: '2026-11-09'
source_filename: live-aware-labs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.liveaware.io/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Live Aware Labs\naid: live-aware-labs\nurl: https://www.liveaware.io/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: for the purpose of training the analysis models used to provide the Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.liveaware.io\n"
source_yaml_url: https://artifacts.apis.io/live-aware-labs/ai-preferences/live-aware-labs-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Live Aware Labs's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Game Development
- Playtesting
- Player Analytics
- Game Analytics
- Video Telemetry
- Developer Tools
- Artificial Intelligence
---
