---
api_specs:
- filename: lumify-ai-admin-api-openapi.yml
  format: yaml
  label: lumify-ai Admin API
  slug: lumify-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-admin-api-openapi.yml
- filename: lumify-ai-agent-api-openapi.yml
  format: yaml
  label: lumify-ai Agent API
  slug: lumify-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-agent-api-openapi.yml
- filename: lumify-ai-app-api-openapi.yml
  format: yaml
  label: lumify-ai App API
  slug: lumify-ai-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-app-api-openapi.yml
- filename: lumify-ai-auth-api-openapi.yml
  format: yaml
  label: lumify-ai Auth API
  slug: lumify-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-auth-api-openapi.yml
- filename: lumify-ai-events-api-openapi.yml
  format: yaml
  label: lumify-ai Events API
  slug: lumify-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-events-api-openapi.yml
- filename: lumify-ai-grade-api-openapi.yml
  format: yaml
  label: lumify-ai Grade API
  slug: lumify-ai-grade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-grade-api-openapi.yml
- filename: lumify-ai-health-api-openapi.yml
  format: yaml
  label: lumify-ai Health API
  slug: lumify-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-health-api-openapi.yml
- filename: lumify-ai-mcp-api-openapi.yml
  format: yaml
  label: lumify-ai MCP API
  slug: lumify-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-mcp-api-openapi.yml
- filename: lumify-ai-oauth-api-openapi.yml
  format: yaml
  label: lumify-ai OAuth API
  slug: lumify-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-oauth-api-openapi.yml
- filename: lumify-ai-players-api-openapi.yml
  format: yaml
  label: lumify-ai Players API
  slug: lumify-ai-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-players-api-openapi.yml
- filename: lumify-ai-public-api-openapi.yml
  format: yaml
  label: lumify-ai Public API
  slug: lumify-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-public-api-openapi.yml
- filename: lumify-ai-resolve-api-openapi.yml
  format: yaml
  label: lumify-ai Resolve API
  slug: lumify-ai-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-resolve-api-openapi.yml
- filename: lumify-ai-sports-api-openapi.yml
  format: yaml
  label: lumify-ai Sports API
  slug: lumify-ai-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-sports-api-openapi.yml
- filename: lumify-ai-teams-api-openapi.yml
  format: yaml
  label: lumify-ai Teams API
  slug: lumify-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-teams-api-openapi.yml
- filename: lumify-ai-trial-api-openapi.yml
  format: yaml
  label: lumify-ai Trial API
  slug: lumify-ai-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-trial-api-openapi.yml
- filename: lumify-ai-webhooks-api-openapi.yml
  format: yaml
  label: lumify-ai Webhooks API
  slug: lumify-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumify-ai/openapi/lumify-ai-webhooks-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Lumify is designed for use by software agents and autonomous systems.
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
    llms_txt_url: https://lumify.ai/llms.txt
    x-probed: https://lumify.ai
  train_ai:
    stance: prohibited
    text: 'The Service may not be used to: Train machine learning models.'
  train_genai:
    stance: prohibited
    text: Fine-tune large language models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: lumify-ai
provenance_date: '2026-11-10'
provider_name: lumify-ai
provider_slug: lumify-ai
slug: lumify-ai-ai-preferences
source_date: '2026-11-10'
source_filename: lumify-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://lumify.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: lumify-ai\naid: lumify-ai\nurl: https://lumify.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: 'The Service may not be used to: Train machine learning models.'\ntrain_genai:\n  stance: prohibited\n  text: Fine-tune large language models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Lumify is designed for use by software agents and autonomous systems.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://lumify.ai/llms.txt\n  x-probed: https://lumify.ai\n"
source_yaml_url: https://artifacts.apis.io/lumify-ai/ai-preferences/lumify-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from lumify-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Sports
- Artificial Intelligence
- Real-Time
- Betting
---
