---
api_specs:
- filename: mem0-agents-api-openapi.yml
  format: yaml
  label: Mem0 Agents API
  slug: mem0-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-agents-api-openapi.yml
- filename: mem0-apps-api-openapi.yml
  format: yaml
  label: Mem0 Apps API
  slug: mem0-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-apps-api-openapi.yml
- filename: mem0-entities-api-openapi.yml
  format: yaml
  label: Mem0 Entities API
  slug: mem0-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-entities-api-openapi.yml
- filename: mem0-events-api-openapi.yml
  format: yaml
  label: Mem0 Events API
  slug: mem0-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-events-api-openapi.yml
- filename: mem0-exports-api-openapi.yml
  format: yaml
  label: Mem0 Exports API
  slug: mem0-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-exports-api-openapi.yml
- filename: mem0-feedback-api-openapi.yml
  format: yaml
  label: Mem0 Feedback API
  slug: mem0-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-feedback-api-openapi.yml
- filename: mem0-memories-api-openapi.yml
  format: yaml
  label: Mem0 Memories API
  slug: mem0-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-memories-api-openapi.yml
- filename: mem0-organizations-api-openapi.yml
  format: yaml
  label: Mem0 Organizations API
  slug: mem0-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-organizations-api-openapi.yml
- filename: mem0-project-api-openapi.yml
  format: yaml
  label: Mem0 Project API
  slug: mem0-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-project-api-openapi.yml
- filename: mem0-projects-api-openapi.yml
  format: yaml
  label: Mem0 Projects API
  slug: mem0-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-projects-api-openapi.yml
- filename: mem0-runs-api-openapi.yml
  format: yaml
  label: Mem0 Runs API
  slug: mem0-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-runs-api-openapi.yml
- filename: mem0-stats-api-openapi.yml
  format: yaml
  label: Mem0 Stats API
  slug: mem0-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-stats-api-openapi.yml
- filename: mem0-users-api-openapi.yml
  format: yaml
  label: Mem0 Users API
  slug: mem0-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-users-api-openapi.yml
- filename: mem0-webhooks-api-openapi.yml
  format: yaml
  label: Mem0 Webhooks API
  slug: mem0-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-webhooks-api-openapi.yml
- filename: mem0-dream-api-openapi.yml
  format: yaml
  label: Mem0 Dream API
  slug: mem0-dream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-dream-api-openapi.yml
- filename: mem0-profiles-api-openapi.yml
  format: yaml
  label: Mem0 Profiles API
  slug: mem0-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mem0/openapi/mem0-profiles-api-openapi.yml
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
    stance: conditional
    text: Inputs will be shared with Third-Party Services that provide the AI Tools in order to generate Outputs.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://mem0.ai/llms.txt
    x-probed: https://mem0.ai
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
name: Mem0
provenance_date: '2026-11-10'
provider_name: Mem0
provider_slug: mem0
slug: mem0-ai-preferences
source_date: '2026-11-10'
source_filename: mem0-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mem0.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mem0\naid: mem0\nurl: https://mem0.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Inputs will be shared with Third-Party Services that provide the AI Tools in order to generate Outputs.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://mem0.ai/llms.txt\n  x-probed: https://mem0.ai\n"
source_yaml_url: https://artifacts.apis.io/mem0/ai-preferences/mem0-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Mem0's own page on 2026-11-10.
synthetic: false
tags:
- Memory
- AI Agents
- Agent Memory
- Context
- LLM
- Retrieval
- Vectors
- LangChain
- CrewAI
- AutoGen
- LlamaIndex
- Open Source
- Infrastructure
---
