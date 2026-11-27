---
api_specs:
- filename: seamless-ai-public-api-openapi-original.json
  format: json
  label: Seamless.AI Public API
  slug: seamless-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seamless-ai/openapi/_original/seamless-ai-public-api-openapi-original.json
- filename: seamless-ai-mcp-api-openapi.yml
  format: yaml
  label: Seamless.AI MCP API
  slug: seamless-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seamless-ai/openapi/seamless-ai-mcp-api-openapi.yml
- filename: seamless-ai-oauth-api-openapi.yml
  format: yaml
  label: Seamless.AI O Auth API
  slug: seamless-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seamless-ai/openapi/seamless-ai-oauth-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any automated procedure to gather information or data from the Services by means of what is commonly called a “bot” or otherwise;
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
    llms_txt_url: https://seamless.ai/llms.txt
    x-probed: https://seamless.ai
  train_ai:
    stance: prohibited
    text: or otherwise incorporate any portion of Seamless Data into your own or others’ products or services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Seamless.AI
provenance_date: '2026-11-10'
provider_name: Seamless.AI
provider_slug: seamless-ai
slug: seamless-ai-ai-preferences
source_date: '2026-11-10'
source_filename: seamless-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://seamless.ai/policies/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Seamless.AI\naid: seamless-ai\nurl: https://seamless.ai/policies/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: or otherwise incorporate any portion of Seamless Data into your own or others’ products or services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any automated procedure to gather information or data from the Services by means of what is commonly\n    called a “bot” or otherwise;\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://seamless.ai/llms.txt\n  x-probed: https://seamless.ai\n"
source_yaml_url: https://artifacts.apis.io/seamless-ai/ai-preferences/seamless-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Seamless.AI's own page on 2026-11-10.
synthetic: false
tags:
- B2B
- Contact Data
- Sales Intelligence
- Prospecting
- Lead Generation
- CRM Enrichment
- Data Enrichment
- MCP
- Agents
- Sales Automation
- A2A
---
