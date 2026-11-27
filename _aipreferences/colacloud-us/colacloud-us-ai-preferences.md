---
api_specs:
- filename: colacloud-us-colas-api-openapi.yml
  format: yaml
  label: COLA Cloud COLAs API
  slug: colacloud-us-colas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/colacloud-us/openapi/colacloud-us-colas-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may use the Services with Agents, Connectors, MCP clients, ChatGPT connectors, scripts, and internal applications if they act on your behalf, comply with these Terms, and stay within your plan limits.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You may use COLA Cloud Output in internal, tenant-private, non-redistributed retrieval workflows, including embeddings or vector search
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://docs.colacloud.us/llms.txt
    x-probed: https://colacloud.us
  train_ai:
    stance: conditional
    text: Train, fine-tune, populate, or improve a model, Agent, Connector, MCP server, API, search tool, lookup product, or data service that provides COLA Cloud-derived results to third parties.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: COLA Cloud
provenance_date: '2026-11-09'
provider_name: COLA Cloud
provider_slug: colacloud-us
slug: colacloud-us-ai-preferences
source_date: '2026-11-09'
source_filename: colacloud-us-ai-preferences.yml
source_heading: AI Preferences
source_page: https://colacloud.us/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: COLA Cloud\naid: colacloud-us\nurl: https://colacloud.us/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Train, fine-tune, populate, or improve a model, Agent, Connector, MCP server, API, search tool, lookup product,\n    or data service that provides COLA Cloud-derived results to third parties.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may use COLA Cloud Output in internal, tenant-private, non-redistributed retrieval workflows, including\n    embeddings or vector search\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: conditional\n  text: You may use the Services with Agents, Connectors, MCP clients, ChatGPT connectors, scripts, and internal\n    applications if they act on your behalf, comply with these Terms, and stay within your plan limits.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://docs.colacloud.us/llms.txt\n  x-probed: https://colacloud.us\n"
source_yaml_url: https://artifacts.apis.io/colacloud-us/ai-preferences/colacloud-us-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from COLA Cloud's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Data
- Alcohol
- Compliance
- Open Data
---
