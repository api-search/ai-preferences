---
api_specs:
- filename: mcpbundles-local-runtime-api-openapi.yml
  format: yaml
  label: MCPBundles Local Runtime API
  slug: mcpbundles-local-runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpbundles/openapi/mcpbundles-local-runtime-api-openapi.yml
- filename: mcpbundles-tunnel-api-openapi.yml
  format: yaml
  label: MCPBundles Tunnel API
  slug: mcpbundles-tunnel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpbundles/openapi/mcpbundles-tunnel-api-openapi.yml
- filename: mcpbundles-graph-ql-api-openapi.yml
  format: yaml
  label: MCPBundles Graph QL API
  slug: mcpbundles-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mcpbundles/openapi/mcpbundles-graph-ql-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Using bots or automated scripts to abuse the service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Tool results and connected-service data may be sent to the MCP client, AI assistant, model provider, or API client you choose for the workflow
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://mcpbundles.com/llms.txt
    x-probed: https://mcpbundles.com
  train_ai:
    stance: conditional
    text: solely for the purpose of providing our services to you
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MCPBundles
provenance_date: '2026-11-10'
provider_name: MCPBundles
provider_slug: mcpbundles
slug: mcpbundles-ai-preferences
source_date: '2026-11-10'
source_filename: mcpbundles-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mcpbundles.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MCPBundles\naid: mcpbundles\nurl: https://www.mcpbundles.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: solely for the purpose of providing our services to you\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Tool results and connected-service data may be sent to the MCP client, AI assistant, model provider, or\n    API client you choose for the workflow\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Using bots or automated scripts to abuse the service\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://mcpbundles.com/llms.txt\n  x-probed: https://mcpbundles.com\n"
source_yaml_url: https://artifacts.apis.io/mcpbundles/ai-preferences/mcpbundles-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from MCPBundles's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Directory
- Managed Cloud Platforms
- Tools
- Integration
---
