---
api_specs:
- filename: lacuna-lacuna-music-api-api-openapi.yml
  format: yaml
  label: Lacuna Music API Events
  slug: lacuna-lacuna-music-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lacuna/openapi/lacuna-lacuna-music-api-api-openapi.yml
- filename: lacuna-music-api-openapi.yml
  format: yaml
  label: Lacuna Music API
  slug: lacuna-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lacuna/openapi/lacuna-music-api-openapi.yml
- filename: lacuna-account-api-openapi.yml
  format: yaml
  label: Lacuna Account API
  slug: lacuna-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lacuna/openapi/lacuna-account-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you won't access via automated means
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: prohibited
    text: Use buying agents.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://www.lacuna.fm/llms.txt
    x-probed: https://www.lacuna.fm
  train_ai:
    stance: prohibited
    text: We do not use uploaded or generated content to train general-purpose AI models.
  train_genai:
    stance: conditional
    text: When you explicitly ask us to create a personal singing voice, we use the recordings you provide to train your private voice model, which is used only to produce the singing you request.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Lacuna
provenance_date: '2026-11-09'
provider_name: Lacuna
provider_slug: lacuna
slug: lacuna-ai-preferences
source_date: '2026-11-09'
source_filename: lacuna-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.lacuna.fm/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Lacuna\naid: lacuna\nurl: https://www.lacuna.fm/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use uploaded or generated content to train general-purpose AI models.\ntrain_genai:\n  stance: conditional\n  text: When you explicitly ask us to create a personal singing voice, we use the recordings you provide to train\n    your private voice model, which is used only to produce the singing you request.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you won't access via automated\
  \ means\nagent_purchases:\n  stance: prohibited\n  text: Use buying agents.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.lacuna.fm/llms.txt\n  x-probed: https://www.lacuna.fm\n"
source_yaml_url: https://artifacts.apis.io/lacuna/ai-preferences/lacuna-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Lacuna's own page on 2026-11-09.
synthetic: false
tags:
- AI Music
- Music Generation
- AI Song Generator
- AI Lyrics Generator
- Audio
- MIDI
- Songwriting
- Generative AI
- MCP Server
- Agent Skills
- A2A
- Developer Tools
- Account
- OAuth
- Authentication
---
