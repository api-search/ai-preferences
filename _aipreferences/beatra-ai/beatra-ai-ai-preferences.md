---
api_specs:
- filename: beatra-ai-account-api-openapi.yml
  format: yaml
  label: Beatra AI Account API
  slug: beatra-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-account-api-openapi.yml
- filename: beatra-ai-account-feedback-api-openapi.yml
  format: yaml
  label: Beatra AI Account Feedback API
  slug: beatra-ai-account-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-account-feedback-api-openapi.yml
- filename: beatra-ai-audio-api-openapi.yml
  format: yaml
  label: Beatra AI Audio API
  slug: beatra-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-audio-api-openapi.yml
- filename: beatra-ai-catalog-api-openapi.yml
  format: yaml
  label: Beatra AI Catalog API
  slug: beatra-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-catalog-api-openapi.yml
- filename: beatra-ai-health-api-openapi.yml
  format: yaml
  label: Beatra AI Health API
  slug: beatra-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-health-api-openapi.yml
- filename: beatra-ai-images-api-openapi.yml
  format: yaml
  label: Beatra AI Images API
  slug: beatra-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-images-api-openapi.yml
- filename: beatra-ai-mcp-device-authorization-api-openapi.yml
  format: yaml
  label: Beatra AI MCP Device Authorization API
  slug: beatra-ai-mcp-device-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-mcp-device-authorization-api-openapi.yml
- filename: beatra-ai-music-api-openapi.yml
  format: yaml
  label: Beatra AI Music API
  slug: beatra-ai-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-music-api-openapi.yml
- filename: beatra-ai-payments-api-openapi.yml
  format: yaml
  label: Beatra AI Payments API
  slug: beatra-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-payments-api-openapi.yml
- filename: beatra-ai-tasks-api-openapi.yml
  format: yaml
  label: Beatra AI Tasks API
  slug: beatra-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-tasks-api-openapi.yml
- filename: beatra-ai-uploads-api-openapi.yml
  format: yaml
  label: Beatra AI Uploads API
  slug: beatra-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-uploads-api-openapi.yml
- filename: beatra-ai-videos-api-openapi.yml
  format: yaml
  label: Beatra AI Videos API
  slug: beatra-ai-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-videos-api-openapi.yml
- filename: beatra-ai-voices-api-openapi.yml
  format: yaml
  label: Beatra AI Voices API
  slug: beatra-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-voices-api-openapi.yml
- filename: beatra-ai-webhooks-api-openapi.yml
  format: yaml
  label: Beatra AI Webhooks API
  slug: beatra-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-webhooks-api-openapi.yml
- filename: beatra-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Beatra AI Chat Completions API
  slug: beatra-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beatra-ai/openapi/beatra-ai-chat-completions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for all activity and charges under your account, including activity by any agent or program you have authorized.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: transmitting it to third-party model providers to execute your tasks
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://beatra.ai/llms.txt
    x-probed: https://beatra.ai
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
name: Beatra AI
provenance_date: '2026-11-09'
provider_name: Beatra AI
provider_slug: beatra-ai
slug: beatra-ai-ai-preferences
source_date: '2026-11-09'
source_filename: beatra-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://beatra.ai/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Beatra AI\naid: beatra-ai\nurl: https://beatra.ai/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: transmitting it to third-party model providers to execute your tasks\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You are responsible for all activity and charges under your account, including activity by any agent or\n    program you have authorized.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n \
  \ content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://beatra.ai/llms.txt\n  x-probed: https://beatra.ai\n"
source_yaml_url: https://artifacts.apis.io/beatra-ai/ai-preferences/beatra-ai-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Beatra AI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Multi-Modal
- Generation
- Social Data
---
