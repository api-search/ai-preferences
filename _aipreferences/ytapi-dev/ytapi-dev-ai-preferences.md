---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: allowed
    text: An AI agent you use can also start a signup for you; the account and its key are created only after the code we email you is entered.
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
    llms_txt_url: https://ytapi.dev/llms.txt
    x-probed: https://ytapi.dev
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
name: ytapi-dev
provenance_date: '2026-11-10'
provider_name: ytapi-dev
provider_slug: ytapi-dev
slug: ytapi-dev-ai-preferences
source_date: '2026-11-10'
source_filename: ytapi-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ytapi.dev/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ytapi-dev\naid: ytapi-dev\nurl: https://ytapi.dev/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: An AI agent you use can also start a signup for you; the account and its key are created only after the\n    code we email you is entered.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://ytapi.dev/llms.txt\n\
  \  x-probed: https://ytapi.dev\n"
source_yaml_url: https://artifacts.apis.io/ytapi-dev/ai-preferences/ytapi-dev-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from ytapi-dev's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Video
- Transcripts
- YouTube
---
