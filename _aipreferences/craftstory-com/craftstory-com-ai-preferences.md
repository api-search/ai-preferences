---
api_specs:
- filename: craftstory-com-audio-api-openapi.yml
  format: yaml
  label: CraftStory Audio API
  slug: craftstory-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-audio-api-openapi.yml
- filename: craftstory-com-craftstory-2-api-openapi.yml
  format: yaml
  label: CraftStory Craftstory 2 API
  slug: craftstory-com-craftstory-2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-craftstory-2-api-openapi.yml
- filename: craftstory-com-flux-3-max-api-openapi.yml
  format: yaml
  label: CraftStory Flux 3 Max API
  slug: craftstory-com-flux-3-max-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-flux-3-max-api-openapi.yml
- filename: craftstory-com-flux-3-video-api-openapi.yml
  format: yaml
  label: CraftStory Flux 3 Video API
  slug: craftstory-com-flux-3-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-flux-3-video-api-openapi.yml
- filename: craftstory-com-gemini-omni-flash-api-openapi.yml
  format: yaml
  label: CraftStory Gemini Omni Flash API
  slug: craftstory-com-gemini-omni-flash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-gemini-omni-flash-api-openapi.yml
- filename: craftstory-com-heygen-video-api-openapi.yml
  format: yaml
  label: CraftStory Heygen Video API
  slug: craftstory-com-heygen-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-heygen-video-api-openapi.yml
- filename: craftstory-com-images-api-openapi.yml
  format: yaml
  label: CraftStory Images API
  slug: craftstory-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-images-api-openapi.yml
- filename: craftstory-com-minimax-h3-api-openapi.yml
  format: yaml
  label: CraftStory Minimax H3 API
  slug: craftstory-com-minimax-h3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-minimax-h3-api-openapi.yml
- filename: craftstory-com-minimax-h3-max-api-openapi.yml
  format: yaml
  label: CraftStory Minimax H3 Max API
  slug: craftstory-com-minimax-h3-max-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-minimax-h3-max-api-openapi.yml
- filename: craftstory-com-models-api-openapi.yml
  format: yaml
  label: CraftStory Models API
  slug: craftstory-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-models-api-openapi.yml
- filename: craftstory-com-music-api-openapi.yml
  format: yaml
  label: CraftStory Music API
  slug: craftstory-com-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-music-api-openapi.yml
- filename: craftstory-com-seedance-api-openapi.yml
  format: yaml
  label: CraftStory Seedance API
  slug: craftstory-com-seedance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-seedance-api-openapi.yml
- filename: craftstory-com-sound-effects-api-openapi.yml
  format: yaml
  label: CraftStory Sound Effects API
  slug: craftstory-com-sound-effects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-sound-effects-api-openapi.yml
- filename: craftstory-com-uploads-api-openapi.yml
  format: yaml
  label: CraftStory Uploads API
  slug: craftstory-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-uploads-api-openapi.yml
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
    content_signals: false
    llms_txt_url: https://craftstory.com/llms.txt
    x-probed: https://craftstory.com
  train_ai:
    stance: prohibited
    text: for the purpose of creating, training, improving or fine-tuning any artificial intelligence (AI) models, machine learning models, or any computational algorithms
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CraftStory
provenance_date: '2026-11-09'
provider_name: CraftStory
provider_slug: craftstory-com
slug: craftstory-com-ai-preferences
source_date: '2026-11-09'
source_filename: craftstory-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://craftstory.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CraftStory\naid: craftstory-com\nurl: https://craftstory.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: for the purpose of creating, training, improving or fine-tuning any artificial intelligence (AI) models,\n    machine learning models, or any computational algorithms\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n \
  \ ai_txt_url: null\n  llms_txt_url: https://craftstory.com/llms.txt\n  x-probed: https://craftstory.com\n"
source_yaml_url: https://artifacts.apis.io/craftstory-com/ai-preferences/craftstory-com-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from CraftStory's own page on 2026-11-09.
synthetic: false
tags:
- Company
- AI Video
- Video Generation
- Avatars
- Generative AI
- Lip Sync
- MCP
---
