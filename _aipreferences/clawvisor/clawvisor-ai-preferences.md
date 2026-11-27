---
api_specs:
- filename: clawvisor-auth-api-openapi.yml
  format: yaml
  label: Clawvisor Auth API
  slug: clawvisor-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawvisor/openapi/clawvisor-auth-api-openapi.yml
- filename: clawvisor-catalog-api-openapi.yml
  format: yaml
  label: Clawvisor Catalog API
  slug: clawvisor-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawvisor/openapi/clawvisor-catalog-api-openapi.yml
- filename: clawvisor-gateway-api-openapi.yml
  format: yaml
  label: Clawvisor Gateway API
  slug: clawvisor-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawvisor/openapi/clawvisor-gateway-api-openapi.yml
- filename: clawvisor-tasks-api-openapi.yml
  format: yaml
  label: Clawvisor Tasks API
  slug: clawvisor-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawvisor/openapi/clawvisor-tasks-api-openapi.yml
- filename: clawvisor-tokens-api-openapi.yml
  format: yaml
  label: Clawvisor Tokens API
  slug: clawvisor-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clawvisor/openapi/clawvisor-tokens-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for all actions taken through your account or instance, including actions initiated by AI agents you configure.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: When enabled, the output of API calls executed on your behalf — which may include email bodies, message content, file contents, contact details, and other data returned by third-party APIs — is sent partially or in full to the configured LLM provider
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.clawvisor.com/llms.txt
    x-probed: https://www.clawvisor.com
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
name: Clawvisor
provenance_date: '2026-11-09'
provider_name: Clawvisor
provider_slug: clawvisor
slug: clawvisor-ai-preferences
source_date: '2026-11-09'
source_filename: clawvisor-ai-preferences.yml
source_heading: AI Preferences
source_page: https://clawvisor.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Clawvisor\naid: clawvisor\nurl: https://clawvisor.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: When enabled, the output of API calls executed on your behalf — which may include email bodies, message\n    content, file contents, contact details, and other data returned by third-party APIs — is sent partially or\n    in full to the configured LLM provider\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You are responsible for all actions\
  \ taken through your account or instance, including actions initiated\n    by AI agents you configure.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.clawvisor.com/llms.txt\n  x-probed: https://www.clawvisor.com\n"
source_yaml_url: https://artifacts.apis.io/clawvisor/ai-preferences/clawvisor-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Clawvisor's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- Authorization
- Security
- Identity
- Access Control
- MCP
- Credential Management
- Governance
- Developer Tools
---
