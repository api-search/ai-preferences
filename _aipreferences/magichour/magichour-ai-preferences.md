---
api_specs:
- filename: magichour-audio-projects-api-openapi.yml
  format: yaml
  label: Magic Hour Audio Projects API
  slug: magichour-audio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magichour/openapi/magichour-audio-projects-api-openapi.yml
- filename: magichour-files-api-openapi.yml
  format: yaml
  label: Magic Hour Files API
  slug: magichour-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magichour/openapi/magichour-files-api-openapi.yml
- filename: magichour-image-projects-api-openapi.yml
  format: yaml
  label: Magic Hour Image Projects API
  slug: magichour-image-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magichour/openapi/magichour-image-projects-api-openapi.yml
- filename: magichour-video-projects-api-openapi.yml
  format: yaml
  label: Magic Hour Video Projects API
  slug: magichour-video-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magichour/openapi/magichour-video-projects-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (v) extract data from the Platform through scraping, harvesting, or similar methods outside the provided interfaces;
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
    llms_txt_url: https://magichour.ai/llms.txt
    x-probed: https://magichour.ai
  train_ai:
    stance: prohibited
    text: We do not sell Prompts, Uploads, or Assets, and we do not use them to train artificial intelligence models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Magic Hour
provenance_date: '2026-11-10'
provider_name: Magic Hour
provider_slug: magichour
slug: magichour-ai-preferences
source_date: '2026-11-10'
source_filename: magichour-ai-preferences.yml
source_heading: AI Preferences
source_page: https://magichour.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Magic Hour\naid: magichour\nurl: https://magichour.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not sell Prompts, Uploads, or Assets, and we do not use them to train artificial intelligence models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (v) extract data from the Platform through scraping, harvesting, or similar methods outside the provided\n    interfaces;\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://magichour.ai/llms.txt\n  x-probed: https://magichour.ai\n"
source_yaml_url: https://artifacts.apis.io/magichour/ai-preferences/magichour-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Magic Hour's own page on 2026-11-10.
synthetic: false
tags:
- AI Video
- Image Generation
- Audio
- Generative AI
- Voice Cloning
- Video Generation
- A2A
---
