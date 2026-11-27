---
api_specs:
- filename: beyond-presence-agents-api-openapi.yml
  format: yaml
  label: Beyond Presence Agents API
  slug: beyond-presence-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-agents-api-openapi.yml
- filename: beyond-presence-authentication-api-openapi.yml
  format: yaml
  label: Beyond Presence Authentication API
  slug: beyond-presence-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-authentication-api-openapi.yml
- filename: beyond-presence-avatars-api-openapi.yml
  format: yaml
  label: Beyond Presence Avatars API
  slug: beyond-presence-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-avatars-api-openapi.yml
- filename: beyond-presence-agent-conversations-api-openapi.yml
  format: yaml
  label: Beyond Presence Agent Conversations API
  slug: beyond-presence-agent-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-agent-conversations-api-openapi.yml
- filename: beyond-presence-agent-integration-api-openapi.yml
  format: yaml
  label: Beyond Presence Agent Integration API
  slug: beyond-presence-agent-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-agent-integration-api-openapi.yml
- filename: beyond-presence-agent-knowledge-files-api-openapi.yml
  format: yaml
  label: Beyond Presence Agent Knowledge Files API
  slug: beyond-presence-agent-knowledge-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-agent-knowledge-files-api-openapi.yml
- filename: beyond-presence-agents-external-apis-api-openapi.yml
  format: yaml
  label: Beyond Presence Agents External APIs API
  slug: beyond-presence-agents-external-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-agents-external-apis-api-openapi.yml
- filename: beyond-presence-speech-to-video-sessions-api-openapi.yml
  format: yaml
  label: Beyond Presence Speech-to-Video Sessions API
  slug: beyond-presence-speech-to-video-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beyond-presence/openapi/beyond-presence-speech-to-video-sessions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: (n) use Interactions for automated actions without appropriate human review and controls for the use case, unless Customer has enabled automation in the admin console or the Order Form and accepts responsibility for such use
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
    content_signals: true
    llms_txt_url: https://docs.bey.dev/llms.txt
    x-probed: https://bey.dev
  train_ai:
    stance: prohibited
    text: Beyond Presence will not use, and will not permit any providers of AI Services (as defined below) to use, any Customer Content to train any artificial intelligence systems or models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Beyond Presence
provenance_date: '2026-11-09'
provider_name: Beyond Presence
provider_slug: beyond-presence
slug: beyond-presence-ai-preferences
source_date: '2026-11-09'
source_filename: beyond-presence-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.beyondpresence.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Beyond Presence\naid: beyond-presence\nurl: https://www.beyondpresence.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Beyond Presence will not use, and will not permit any providers of AI Services (as defined below) to use,\n    any Customer Content to train any artificial intelligence systems or models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: (n) use Interactions for automated actions without appropriate\
  \ human review and controls for the use case,\n    unless Customer has enabled automation in the admin console or the Order Form and accepts responsibility for\n    such use\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://docs.bey.dev/llms.txt\n  x-probed: https://bey.dev\n"
source_yaml_url: https://artifacts.apis.io/beyond-presence/ai-preferences/beyond-presence-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Beyond Presence's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Ai Enterprise Software
- Artificial Intelligence
- Avatars
- Video
- Conversational AI
- Agents
- Speech To Video
- Real-Time Communication
- A2A
---
