---
api_specs:
- filename: toolhouse-agent-runs-api-openapi.yml
  format: yaml
  label: Toolhouse Agent Runs API
  slug: toolhouse-agent-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolhouse/openapi/toolhouse-agent-runs-api-openapi.yml
- filename: toolhouse-api-keys-api-openapi.yml
  format: yaml
  label: Toolhouse API Keys API
  slug: toolhouse-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolhouse/openapi/toolhouse-api-keys-api-openapi.yml
- filename: toolhouse-backoffice-api-openapi.yml
  format: yaml
  label: Toolhouse Backoffice API
  slug: toolhouse-backoffice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolhouse/openapi/toolhouse-backoffice-api-openapi.yml
- filename: toolhouse-logs-api-openapi.yml
  format: yaml
  label: Toolhouse Logs API
  slug: toolhouse-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolhouse/openapi/toolhouse-logs-api-openapi.yml
- filename: toolhouse-metrics-api-openapi.yml
  format: yaml
  label: Toolhouse Metrics API
  slug: toolhouse-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolhouse/openapi/toolhouse-metrics-api-openapi.yml
- filename: toolhouse-sdk-api-api-openapi.yml
  format: yaml
  label: Toolhouse SDK API
  slug: toolhouse-sdk-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolhouse/openapi/toolhouse-sdk-api-api-openapi.yml
- filename: toolhouse-user-api-api-openapi.yml
  format: yaml
  label: Toolhouse User API
  slug: toolhouse-user-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolhouse/openapi/toolhouse-user-api-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated systems to access the Platform except through provided APIs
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
    llms_txt_url: null
    x-probed: https://toolhouse.ai
  train_ai:
    stance: prohibited
    text: Using the Platform, its tools, services, or infrastructure to train, fine-tune, or develop any AI Models
  train_genai:
    stance: prohibited
    text: This prohibition applies to all forms of machine learning, including but not limited to supervised learning, unsupervised learning, reinforcement learning, and transfer learning.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Toolhouse
provenance_date: '2026-11-10'
provider_name: Toolhouse
provider_slug: toolhouse
slug: toolhouse-ai-preferences
source_date: '2026-11-10'
source_filename: toolhouse-ai-preferences.yml
source_heading: AI Preferences
source_page: https://toolhouse.ai/en/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Toolhouse\naid: toolhouse\nurl: https://toolhouse.ai/en/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Using the Platform, its tools, services, or infrastructure to train, fine-tune, or develop any AI Models\ntrain_genai:\n  stance: prohibited\n  text: This prohibition applies to all forms of machine learning, including but not limited to supervised learning,\n    unsupervised learning, reinforcement learning, and transfer learning.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated\
  \ systems to access the Platform except through provided APIs\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://toolhouse.ai\n"
source_yaml_url: https://artifacts.apis.io/toolhouse/ai-preferences/toolhouse-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Toolhouse's own page on 2026-11-10.
synthetic: false
tags:
- Agent Infrastructure
- AI Agents
- AI Workers
- Backend-as-a-Service
- MCP
- MCP Discovery
- RAG
- Tools
- Workers API
---
