---
api_specs:
- filename: spicyapi-com-agent-tools-api-openapi.yml
  format: yaml
  label: spicyapi-com Agent tools API
  slug: spicyapi-com-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-agent-tools-api-openapi.yml
- filename: spicyapi-com-audio-api-openapi.yml
  format: yaml
  label: spicyapi-com Audio API
  slug: spicyapi-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-audio-api-openapi.yml
- filename: spicyapi-com-characters-api-openapi.yml
  format: yaml
  label: spicyapi-com Characters API
  slug: spicyapi-com-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-characters-api-openapi.yml
- filename: spicyapi-com-core-api-openapi.yml
  format: yaml
  label: spicyapi-com Core API
  slug: spicyapi-com-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-core-api-openapi.yml
- filename: spicyapi-com-default-api-openapi.yml
  format: yaml
  label: spicyapi-com Default API
  slug: spicyapi-com-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-default-api-openapi.yml
- filename: spicyapi-com-embeddings-api-openapi.yml
  format: yaml
  label: spicyapi-com Embeddings API
  slug: spicyapi-com-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-embeddings-api-openapi.yml
- filename: spicyapi-com-guarded-api-openapi.yml
  format: yaml
  label: spicyapi-com Guarded API
  slug: spicyapi-com-guarded-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-guarded-api-openapi.yml
- filename: spicyapi-com-images-api-openapi.yml
  format: yaml
  label: spicyapi-com Images API
  slug: spicyapi-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-images-api-openapi.yml
- filename: spicyapi-com-live-calls-api-openapi.yml
  format: yaml
  label: spicyapi-com Live calls API
  slug: spicyapi-com-live-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-live-calls-api-openapi.yml
- filename: spicyapi-com-moderation-api-openapi.yml
  format: yaml
  label: spicyapi-com Moderation API
  slug: spicyapi-com-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-moderation-api-openapi.yml
- filename: spicyapi-com-video-api-openapi.yml
  format: yaml
  label: spicyapi-com Video API
  slug: spicyapi-com-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-video-api-openapi.yml
- filename: spicyapi-com-chat-completions-api-openapi.yml
  format: yaml
  label: spicyapi-com Chat Completions API
  slug: spicyapi-com-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spicyapi-com/openapi/spicyapi-com-chat-completions-api-openapi.yml
claim_count: 3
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
    stance: allowed
    text: The third-party model providers that run generation process your Input and Output under their own terms, which may allow them to use it to improve their own models.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.spicyapi.com/llms.txt
    x-probed: https://spicyapi.com
  train_ai:
    stance: prohibited
    text: We do not use your Input or Output to train AI models.
  train_genai:
    stance: prohibited
    text: We do not use your Input or Output to train AI models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: spicyapi-com
provenance_date: '2026-11-10'
provider_name: spicyapi-com
provider_slug: spicyapi-com
slug: spicyapi-com-ai-preferences
source_date: '2026-11-10'
source_filename: spicyapi-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.spicyapi.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: spicyapi-com\naid: spicyapi-com\nurl: https://www.spicyapi.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your Input or Output to train AI models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use your Input or Output to train AI models.\nai_use:\n  stance: allowed\n  text: The third-party model providers that run generation process your Input and Output under their own terms,\n    which may allow them to use it to improve their own models.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.spicyapi.com/llms.txt\n  x-probed: https://spicyapi.com\n"
source_yaml_url: https://artifacts.apis.io/spicyapi-com/ai-preferences/spicyapi-com-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from spicyapi-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Adult
- Image Generation
- Video Generation
- Voice
---
