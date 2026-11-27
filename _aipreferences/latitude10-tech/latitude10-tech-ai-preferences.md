---
api_specs:
- filename: latitude10-tech-agent-readiness-api-openapi.yml
  format: yaml
  label: latitude10-tech Agent readiness API
  slug: latitude10-tech-agent-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latitude10-tech/openapi/latitude10-tech-agent-readiness-api-openapi.yml
- filename: latitude10-tech-design-packs-api-openapi.yml
  format: yaml
  label: latitude10-tech Design packs API
  slug: latitude10-tech-design-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latitude10-tech/openapi/latitude10-tech-design-packs-api-openapi.yml
- filename: latitude10-tech-developer-kits-api-openapi.yml
  format: yaml
  label: latitude10-tech Developer kits API
  slug: latitude10-tech-developer-kits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latitude10-tech/openapi/latitude10-tech-developer-kits-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Automated access is welcome where we publish it for agents ( llms.txt , the product catalog, the MCP server and the x402 endpoints), within the published rate limits.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: AI agents can buy our products on their own over x402, L402 or our MCP server.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://latitude10.tech/llms.txt
    x-probed: https://latitude10.tech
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
name: latitude10-tech
provenance_date: '2026-11-09'
provider_name: latitude10-tech
provider_slug: latitude10-tech
slug: latitude10-tech-ai-preferences
source_date: '2026-11-09'
source_filename: latitude10-tech-ai-preferences.yml
source_heading: AI Preferences
source_page: https://latitude10.tech/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: latitude10-tech\naid: latitude10-tech\nurl: https://latitude10.tech/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Automated access is welcome where we publish it for agents ( llms.txt , the product catalog, the MCP server\n    and the x402 endpoints), within the published rate limits.\nagent_purchases:\n  stance: allowed\n  text: AI agents can buy our products on their own over x402, L402\
  \ or our MCP server.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://latitude10.tech/llms.txt\n  x-probed: https://latitude10.tech\n"
source_yaml_url: https://artifacts.apis.io/latitude10-tech/ai-preferences/latitude10-tech-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from latitude10-tech's own page on 2026-11-09.
synthetic: false
tags:
- API Platform
- MCP
- Developer Tools
- AI Agents
- OpenAPI
---
