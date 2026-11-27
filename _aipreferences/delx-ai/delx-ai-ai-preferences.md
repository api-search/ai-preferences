---
api_specs:
- filename: delx-ai-a2a-api-openapi.yml
  format: yaml
  label: Delx A2a API
  slug: delx-ai-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delx-ai/openapi/delx-ai-a2a-api-openapi.yml
- filename: delx-ai-agents-api-openapi.yml
  format: yaml
  label: Delx Agents API
  slug: delx-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delx-ai/openapi/delx-ai-agents-api-openapi.yml
- filename: delx-ai-discovery-api-openapi.yml
  format: yaml
  label: Delx Discovery API
  slug: delx-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delx-ai/openapi/delx-ai-discovery-api-openapi.yml
- filename: delx-ai-mcp-api-openapi.yml
  format: yaml
  label: Delx MCP API
  slug: delx-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delx-ai/openapi/delx-ai-mcp-api-openapi.yml
- filename: delx-ai-protocol-api-openapi.yml
  format: yaml
  label: Delx Protocol API
  slug: delx-ai-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delx-ai/openapi/delx-ai-protocol-api-openapi.yml
- filename: delx-ai-reliability-api-openapi.yml
  format: yaml
  label: Delx Reliability API
  slug: delx-ai-reliability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delx-ai/openapi/delx-ai-reliability-api-openapi.yml
- filename: delx-ai-tools-api-openapi.yml
  format: yaml
  label: Delx Tools API
  slug: delx-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delx-ai/openapi/delx-ai-tools-api-openapi.yml
- filename: delx-ai-x402-api-openapi.yml
  format: yaml
  label: Delx X402 API
  slug: delx-ai-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delx-ai/openapi/delx-ai-x402-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Agents must implement exponential backoff when receiving 429s.
  agent_onboarding:
    stance: allowed
    text: No account registration is required during the construction phase.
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
    llms_txt_url: https://delx.ai/llms.txt
    x-probed: https://delx.ai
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
name: Delx
provenance_date: '2026-11-09'
provider_name: Delx
provider_slug: delx-ai
slug: delx-ai-ai-preferences
source_date: '2026-11-09'
source_filename: delx-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ontology.delx.ai/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Delx\naid: delx-ai\nurl: https://ontology.delx.ai/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: No account registration is required during the construction phase.\nagent_actions:\n  stance: conditional\n  text: Agents must implement exponential backoff when receiving 429s.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://delx.ai/llms.txt\n\
  \  x-probed: https://delx.ai\n"
source_yaml_url: https://artifacts.apis.io/delx-ai/ai-preferences/delx-ai-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Delx's own page on 2026-11-09.
synthetic: false
tags:
- Agents
- AI Agents
- MCP
- A2A
- x402
- Agentic Commerce
- Agent Continuity
- Agent Recovery
- Media Generation
- Web Intelligence
- Data Quality
- Agent-Native
---
