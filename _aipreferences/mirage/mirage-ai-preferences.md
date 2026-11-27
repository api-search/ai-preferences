---
api_specs:
- filename: mirage-audio-api-openapi.yml
  format: yaml
  label: Mirage Audio API
  slug: mirage-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mirage/openapi/mirage-audio-api-openapi.yml
- filename: mirage-health-api-openapi.yml
  format: yaml
  label: Mirage Health API
  slug: mirage-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mirage/openapi/mirage-health-api-openapi.yml
- filename: mirage-internal-api-openapi.yml
  format: yaml
  label: Mirage Internal API
  slug: mirage-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mirage/openapi/mirage-internal-api-openapi.yml
- filename: mirage-meta-text-overlays-api-openapi.yml
  format: yaml
  label: Mirage Meta Text Overlays API
  slug: mirage-meta-text-overlays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mirage/openapi/mirage-meta-text-overlays-api-openapi.yml
- filename: mirage-root-api-openapi.yml
  format: yaml
  label: Mirage Root API
  slug: mirage-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mirage/openapi/mirage-root-api-openapi.yml
- filename: mirage-video-captions-api-openapi.yml
  format: yaml
  label: Mirage Video Captions API
  slug: mirage-video-captions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mirage/openapi/mirage-video-captions-api-openapi.yml
- filename: mirage-videos-api-openapi.yml
  format: yaml
  label: Mirage Videos API
  slug: mirage-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mirage/openapi/mirage-videos-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc., to access the Services in a manner that sends more request messages to Mirage servers than a human can reasonably produce
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: the Services will automatically transcribe, caption, clip and/or otherwise transform your Input using our artificial intelligence and other technology tools
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://captions.ai/llms.txt
    x-probed: https://www.captions.ai
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mirage
provenance_date: '2026-11-10'
provider_name: Mirage
provider_slug: mirage
slug: mirage-ai-preferences
source_date: '2026-11-10'
source_filename: mirage-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mirage.app/legal/captions-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mirage\naid: mirage\nurl: https://mirage.app/legal/captions-terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: the Services will automatically transcribe, caption, clip and/or otherwise transform your Input using our\n    artificial intelligence and other technology tools\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any automated system, including without limitation “robots,” “spiders,” “offline readers,” etc., to\n\
  \    access the Services in a manner that sends more request messages to Mirage servers than a human can reasonably\n    produce\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://captions.ai/llms.txt\n  x-probed: https://www.captions.ai\n"
source_yaml_url: https://artifacts.apis.io/mirage/ai-preferences/mirage-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Mirage's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Video
- Video Generation
- Captions
- Media
- Content Creation
- Text-to-Speech
- Machine Learning
---
