---
api_specs:
- filename: descript-api-endpoints-api-openapi.yml
  format: yaml
  label: Descript API Endpoints API
  slug: descript-api-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descript/openapi/descript-api-endpoints-api-openapi.yml
- filename: descript-edit-in-descript-api-openapi.yml
  format: yaml
  label: Descript Edit in Descript API
  slug: descript-edit-in-descript-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descript/openapi/descript-edit-in-descript-api-openapi.yml
- filename: descript-export-from-descript-api-openapi.yml
  format: yaml
  label: Descript Export from Descript API
  slug: descript-export-from-descript-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descript/openapi/descript-export-from-descript-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any data mining, robots or similar data gathering or extraction methods designed to scrape or extract data from the Descript Service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Certain features of the Descript Service use artificial intelligence tools and other technology (the “Generative Tools”) to generate text, audio, video, and other content (“Output”) in response to prompts
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.descript.com/llms.txt
    x-probed: https://www.descript.com
  train_ai:
    stance: conditional
    text: This includes use by Descript to train, improve, and develop its models and technologies (unless you have opted out of such use)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Descript
provenance_date: '2026-11-09'
provider_name: Descript
provider_slug: descript
slug: descript-ai-preferences
source_date: '2026-11-09'
source_filename: descript-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.descript.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Descript\naid: descript\nurl: https://www.descript.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: This includes use by Descript to train, improve, and develop its models and technologies (unless you have\n    opted out of such use)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Certain features of the Descript Service use artificial intelligence tools and other technology (the “Generative\n    Tools”) to generate text, audio, video, and other content (“Output”) in response to prompts\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: prohibited\n  text: use any data mining, robots or similar data gathering or extraction methods designed to scrape or extract\n    data from the Descript Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.descript.com/llms.txt\n  x-probed: https://www.descript.com\n"
source_yaml_url: https://artifacts.apis.io/descript/ai-preferences/descript-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Descript's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Audio Editing
- Captions
- Media
- Podcasts
- Transcription
- Video Editing
- Audio
---
