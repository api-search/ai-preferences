---
api_specs:
- filename: suno-lyrics-api-openapi.yml
  format: yaml
  label: Suno Lyrics API
  slug: suno-lyrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suno/openapi/suno-lyrics-api-openapi.yml
- filename: suno-music-api-openapi.yml
  format: yaml
  label: Suno Music API
  slug: suno-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suno/openapi/suno-music-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: engage in or use any data mining, robots, scraping, or similar data gathering or extraction methods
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
    llms_txt_url: https://suno.com/llms.txt
    x-probed: https://suno.com
  train_ai:
    stance: allowed
    text: to train, develop, fine-tune or otherwise improve the Service and any related artificial intelligence or machine learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Suno
provenance_date: '2026-11-10'
provider_name: Suno, Inc.
provider_slug: suno
slug: suno-ai-preferences
source_date: '2026-11-10'
source_filename: suno-ai-preferences.yml
source_heading: AI Preferences
source_page: https://suno.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Suno\naid: suno\nurl: https://suno.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: to train, develop, fine-tune or otherwise improve the Service and any related artificial intelligence or\n    machine learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: engage in or use any data mining, robots, scraping, or similar data gathering or extraction methods\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://suno.com/llms.txt\n  x-probed: https://suno.com\n"
source_yaml_url: https://artifacts.apis.io/suno/ai-preferences/suno-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Suno's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- Music Generation
- Audio
- Generative
- Text-to-Speech
- Music
---
