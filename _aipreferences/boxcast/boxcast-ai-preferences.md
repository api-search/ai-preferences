---
claim_count: 2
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
    stance: allowed
    text: process through AI systems
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.boxcast.com
  train_ai:
    stance: allowed
    text: you grant BoxCast a nonexclusive, royalty-free, perpetual, transferable, irrevocable, worldwide, and fully sublicensable right to use Input
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BoxCast
provenance_date: '2026-11-09'
provider_name: BoxCast
provider_slug: boxcast
slug: boxcast-ai-preferences
source_date: '2026-11-09'
source_filename: boxcast-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.boxcast.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BoxCast\naid: boxcast\nurl: https://www.boxcast.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: you grant BoxCast a nonexclusive, royalty-free, perpetual, transferable, irrevocable, worldwide, and fully\n    sublicensable right to use Input\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: process through AI systems\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://www.boxcast.com\n"
source_yaml_url: https://artifacts.apis.io/boxcast/ai-preferences/boxcast-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from BoxCast's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Video
- Streaming
- Live
- Platform
---
