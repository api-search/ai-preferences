---
api_specs:
- filename: anamai-avatars-api-openapi.yml
  format: yaml
  label: Anam.ai Avatars API
  slug: anamai-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-avatars-api-openapi.yml
- filename: anamai-engine-api-openapi.yml
  format: yaml
  label: Anam.ai Engine API
  slug: anamai-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-engine-api-openapi.yml
- filename: anamai-knowledge-api-openapi.yml
  format: yaml
  label: Anam.ai Knowledge API
  slug: anamai-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-knowledge-api-openapi.yml
- filename: anamai-meetings-api-openapi.yml
  format: yaml
  label: Anam.ai Meetings API
  slug: anamai-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-meetings-api-openapi.yml
- filename: anamai-personas-api-openapi.yml
  format: yaml
  label: Anam.ai Personas API
  slug: anamai-personas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-personas-api-openapi.yml
- filename: anamai-sessions-api-openapi.yml
  format: yaml
  label: Anam.ai Sessions API
  slug: anamai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-sessions-api-openapi.yml
- filename: anamai-share-links-api-openapi.yml
  format: yaml
  label: Anam.ai Share Links API
  slug: anamai-share-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-share-links-api-openapi.yml
- filename: anamai-tools-api-openapi.yml
  format: yaml
  label: Anam.ai Tools API
  slug: anamai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-tools-api-openapi.yml
- filename: anamai-voices-api-openapi.yml
  format: yaml
  label: Anam.ai Voices API
  slug: anamai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-voices-api-openapi.yml
- filename: anamai-llms-api-openapi.yml
  format: yaml
  label: Anam.ai LL Ms API
  slug: anamai-llms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-llms-api-openapi.yml
- filename: anamai-avatar-videos-api-openapi.yml
  format: yaml
  label: Anam.ai Avatar Videos API
  slug: anamai-avatar-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-avatar-videos-api-openapi.yml
- filename: anamai-pronunciation-dictionaries-api-openapi.yml
  format: yaml
  label: Anam.ai Pronunciation Dictionaries API
  slug: anamai-pronunciation-dictionaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anamai/openapi/anamai-pronunciation-dictionaries-api-openapi.yml
claim_count: 2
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
    stance: conditional
    text: certain Connected Data may be used as part of certain ‘retrieval augmented generation’ related processing to enhance the functionality of the Anam Services
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://anam.ai/llms.txt
    x-probed: https://anam.ai
  train_ai:
    stance: prohibited
    text: Anam will not use, and will not permit any providers of AI Services (as defined below) to use, any Customer Content to train any artificial intelligence systems or models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Anam.ai
provenance_date: '2026-11-09'
provider_name: Anam.ai
provider_slug: anamai
slug: anamai-ai-preferences
source_date: '2026-11-09'
source_filename: anamai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://anam.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Anam.ai\naid: anamai\nurl: https://anam.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Anam will not use, and will not permit any providers of AI Services (as defined below) to use, any Customer\n    Content to train any artificial intelligence systems or models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: certain Connected Data may be used as part of certain ‘retrieval augmented generation’ related processing\n    to enhance the functionality of the Anam Services\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://anam.ai/llms.txt\n  x-probed: https://anam.ai\n"
source_yaml_url: https://artifacts.apis.io/anamai/ai-preferences/anamai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Anam.ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- AI Avatars
- Conversational AI
- Real-Time Video
- WebRTC
- Digital Humans
- Generative AI
---
