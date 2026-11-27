---
api_specs:
- filename: reactor-helios-asyncapi.yml
  format: yaml
  label: Reactor Realtime Video API
  slug: reactor-realtime-video-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/reactor/asyncapi/reactor-helios-asyncapi.yml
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
    content_signals: true
    llms_txt_url: https://www.reactor.inc/llms.txt
    x-probed: https://reactor.inc
  train_ai:
    stance: prohibited
    text: we will not use your User Content or Output to develop or improve the Service or our other products and services without your separate prior written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Reactor
provenance_date: '2026-11-10'
provider_name: Reactor
provider_slug: reactor
slug: reactor-ai-preferences
source_date: '2026-11-10'
source_filename: reactor-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.reactor.inc/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Reactor\naid: reactor\nurl: https://www.reactor.inc/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: we will not use your User Content or Output to develop or improve the Service or our other products and\n    services without your separate prior written consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.reactor.inc/llms.txt\n  x-probed: https://reactor.inc\n"
source_yaml_url: https://artifacts.apis.io/reactor/ai-preferences/reactor-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Reactor's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Video
- Generative AI
- Real-Time
- WebRTC
- Streaming
- SDK
- Media
---
