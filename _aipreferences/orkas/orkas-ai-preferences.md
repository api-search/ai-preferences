---
api_specs:
- filename: orkas-audio-api-openapi.yml
  format: yaml
  label: Orkas Audio API
  slug: orkas-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orkas/openapi/orkas-audio-api-openapi.yml
- filename: orkas-images-api-openapi.yml
  format: yaml
  label: Orkas Images API
  slug: orkas-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orkas/openapi/orkas-images-api-openapi.yml
- filename: orkas-openapi-json-api-openapi.yml
  format: yaml
  label: Orkas Openapi.json API
  slug: orkas-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orkas/openapi/orkas-openapi-json-api-openapi.yml
- filename: orkas-search-api-openapi.yml
  format: yaml
  label: Orkas Search API
  slug: orkas-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orkas/openapi/orkas-search-api-openapi.yml
- filename: orkas-videos-api-openapi.yml
  format: yaml
  label: Orkas Videos API
  slug: orkas-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orkas/openapi/orkas-videos-api-openapi.yml
- filename: orkas-chat-completions-api-openapi.yml
  format: yaml
  label: Orkas Chat Completions API
  slug: orkas-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orkas/openapi/orkas-chat-completions-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: you authorize Orkas, the desktop client, and any managed connector provider used for that connector to act on your behalf against that service within the scopes you grant.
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
    llms_txt_url: https://orkas.ai/llms.txt
    x-probed: https://orkas.ai
  train_ai:
    stance: prohibited
    text: We do not use your content to train AI models.
  train_genai:
    stance: prohibited
    text: We do not use your content to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Orkas
provenance_date: '2026-11-10'
provider_name: Orkas
provider_slug: orkas
slug: orkas-ai-preferences
source_date: '2026-11-10'
source_filename: orkas-ai-preferences.yml
source_heading: AI Preferences
source_page: https://orkas.ai/views/legal/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Orkas\naid: orkas\nurl: https://orkas.ai/views/legal/terms.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your content to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your content to train AI models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: you authorize Orkas, the desktop client, and any managed connector provider used for that connector to act\n    on your behalf against that service within the scopes you grant.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://orkas.ai/llms.txt\n  x-probed: https://orkas.ai\n"
source_yaml_url: https://artifacts.apis.io/orkas/ai-preferences/orkas-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Orkas's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Chatbots
- Media
---
