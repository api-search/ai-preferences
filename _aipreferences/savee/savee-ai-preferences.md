---
api_specs:
- filename: savee-boards-api-openapi.yml
  format: yaml
  label: Savee Boards API
  slug: savee-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/savee/openapi/savee-boards-api-openapi.yml
- filename: savee-saves-api-openapi.yml
  format: yaml
  label: Savee Saves API
  slug: savee-saves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/savee/openapi/savee-saves-api-openapi.yml
- filename: savee-search-api-openapi.yml
  format: yaml
  label: Savee Search API
  slug: savee-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/savee/openapi/savee-search-api-openapi.yml
- filename: savee-system-api-openapi.yml
  format: yaml
  label: Savee System API
  slug: savee-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/savee/openapi/savee-system-api-openapi.yml
- filename: savee-user-api-openapi.yml
  format: yaml
  label: Savee User API
  slug: savee-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/savee/openapi/savee-user-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Search engine and AI crawlers that follow our robots.txt are welcome.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: An AI assistant reading Savee Content to respond to you is fine.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://savee.com/llms.txt
    x-probed: https://savee.com
  train_ai:
    stance: prohibited
    text: You may not use Savee Content, or let anyone else use it, to train, fine-tune, distill, or evaluate any artificial intelligence or machine learning model
  train_genai:
    stance: prohibited
    text: You may not use Savee Content, or let anyone else use it, to train, fine-tune, distill, or evaluate any artificial intelligence or machine learning model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Savee
provenance_date: '2026-11-10'
provider_name: Savee
provider_slug: savee
slug: savee-ai-preferences
source_date: '2026-11-10'
source_filename: savee-ai-preferences.yml
source_heading: AI Preferences
source_page: https://savee.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Savee\naid: savee\nurl: https://savee.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use Savee Content, or let anyone else use it, to train, fine-tune, distill, or evaluate any\n    artificial intelligence or machine learning model\ntrain_genai:\n  stance: prohibited\n  text: You may not use Savee Content, or let anyone else use it, to train, fine-tune, distill, or evaluate any\n    artificial intelligence or machine learning model\nai_use:\n  stance: allowed\n  text: An AI assistant reading Savee Content to respond to you is fine.\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Search engine and AI crawlers that follow our robots.txt are welcome.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://savee.com/llms.txt\n  x-probed: https://savee.com\n"
source_yaml_url: https://artifacts.apis.io/savee/ai-preferences/savee-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Savee's own page on 2026-11-10.
synthetic: false
tags:
- Design
- visual inspiration
- Image
- Creative
- Moodboards
- Artificial Intelligence
---
