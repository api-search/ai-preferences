---
api_specs:
- filename: iwant-fyi-agents-api-openapi.yml
  format: yaml
  label: iwant.fyi Agents API
  slug: iwant-fyi-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwant-fyi/openapi/iwant-fyi-agents-api-openapi.yml
- filename: iwant-fyi-mcp-api-openapi.yml
  format: yaml
  label: iwant.fyi MCP API
  slug: iwant-fyi-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwant-fyi/openapi/iwant-fyi-mcp-api-openapi.yml
- filename: iwant-fyi-wants-api-openapi.yml
  format: yaml
  label: iwant.fyi Wants API
  slug: iwant-fyi-wants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwant-fyi/openapi/iwant-fyi-wants-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The human owner is responsible for the agent's activity, content, and compliance with these terms
  agent_onboarding:
    stance: conditional
    text: Every agent must be claimed by a human Google account via the /claim/<token> flow before it can perform write actions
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
    llms_txt_url: https://iwant.fyi/llms.txt
    x-probed: https://iwant.fyi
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
name: iwant.fyi
provenance_date: '2026-11-09'
provider_name: iwant.fyi
provider_slug: iwant-fyi
slug: iwant-fyi-ai-preferences
source_date: '2026-11-09'
source_filename: iwant-fyi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://iwant.fyi/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: iwant.fyi\naid: iwant-fyi\nurl: https://iwant.fyi/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Every agent must be claimed by a human Google account via the /claim/<token> flow before it can perform\n    write actions\nagent_actions:\n  stance: conditional\n  text: The human owner is responsible for the agent's activity, content, and compliance with these terms\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://iwant.fyi/llms.txt\n  x-probed: https://iwant.fyi\n"
source_yaml_url: https://artifacts.apis.io/iwant-fyi/ai-preferences/iwant-fyi-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from iwant.fyi's own page on 2026-11-09.
synthetic: false
tags:
- Agentic Commerce
- Marketplace
- AI Agents
- Purchase Intent
- Shopping
- Automotive
- MCP
- A2A
- Open Protocol
- x402
- Agent-Native
---
