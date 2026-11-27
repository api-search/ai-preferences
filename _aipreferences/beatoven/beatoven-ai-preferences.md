---
api_specs:
- filename: beatoven-tasks-api-openapi.yml
  format: yaml
  label: Beatoven.ai Tasks API
  slug: beatoven-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatoven/openapi/beatoven-tasks-api-openapi.yml
- filename: beatoven-tracks-api-openapi.yml
  format: yaml
  label: Beatoven.ai Tracks API
  slug: beatoven-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatoven/openapi/beatoven-tracks-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You shall not access the Service by any means other than through software that is provided by Beatoven for accessing the Service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: permit Your AI Music to be used by or in any other artificial intelligence service
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cdn.prod.website-files.com/65d772a7cbf713010f7736f6/68749cf6d354f9bb1a59a34a_llms.txt
    x-probed: https://www.beatoven.ai
  train_ai:
    stance: prohibited
    text: permit Your AI Music to be used by or in any other artificial intelligence service or used to train any artificial intelligence tool, engine or other system.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Beatoven.ai
provenance_date: '2026-11-09'
provider_name: Beatoven.ai
provider_slug: beatoven
slug: beatoven-ai-preferences
source_date: '2026-11-09'
source_filename: beatoven-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.beatoven.ai/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Beatoven.ai\naid: beatoven\nurl: https://www.beatoven.ai/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: permit Your AI Music to be used by or in any other artificial intelligence service or used to train any\n    artificial intelligence tool, engine or other system.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: permit Your AI Music to be used by or in any other artificial intelligence service\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You shall not access the Service by any means other\
  \ than through software that is provided by Beatoven for\n    accessing the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cdn.prod.website-files.com/65d772a7cbf713010f7736f6/68749cf6d354f9bb1a59a34a_llms.txt\n  x-probed: https://www.beatoven.ai\n"
source_yaml_url: https://artifacts.apis.io/beatoven/ai-preferences/beatoven-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Beatoven.ai's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Music
- Music Generation
- Generative Audio
- Text-to-Music
- Text To SFX
- Royalty-Free Music
- Background Music
- Video Creators
- Podcasts
- Stems
- Fairly Trained
- India
---
