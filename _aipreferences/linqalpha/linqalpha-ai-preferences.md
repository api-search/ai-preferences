---
api_specs:
- filename: linqalpha-briefing-api-openapi.yml
  format: yaml
  label: LinqAlpha Briefing API
  slug: linqalpha-briefing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-briefing-api-openapi.yml
- filename: linqalpha-connectors-api-openapi.yml
  format: yaml
  label: LinqAlpha Connectors API
  slug: linqalpha-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-connectors-api-openapi.yml
- filename: linqalpha-data-api-openapi.yml
  format: yaml
  label: LinqAlpha Data API
  slug: linqalpha-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-data-api-openapi.yml
- filename: linqalpha-feedback-api-openapi.yml
  format: yaml
  label: LinqAlpha Feedback API
  slug: linqalpha-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-feedback-api-openapi.yml
- filename: linqalpha-mcp-api-openapi.yml
  format: yaml
  label: LinqAlpha MCP API
  slug: linqalpha-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-mcp-api-openapi.yml
- filename: linqalpha-rms-api-openapi.yml
  format: yaml
  label: LinqAlpha RMS API
  slug: linqalpha-rms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-rms-api-openapi.yml
- filename: linqalpha-search-api-openapi.yml
  format: yaml
  label: LinqAlpha Search API
  slug: linqalpha-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-search-api-openapi.yml
- filename: linqalpha-source-management-api-openapi.yml
  format: yaml
  label: LinqAlpha Source Management API
  slug: linqalpha-source-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-source-management-api-openapi.yml
- filename: linqalpha-status-api-openapi.yml
  format: yaml
  label: LinqAlpha Status API
  slug: linqalpha-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-status-api-openapi.yml
- filename: linqalpha-vault-api-openapi.yml
  format: yaml
  label: LinqAlpha Vault API
  slug: linqalpha-vault-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linqalpha/openapi/linqalpha-vault-api-openapi.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://linqalpha.com
  train_ai:
    stance: prohibited
    text: LinqAlpha will not train any AI models using your queries.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: LinqAlpha
provenance_date: '2026-11-09'
provider_name: LinqAlpha
provider_slug: linqalpha
slug: linqalpha-ai-preferences
source_date: '2026-11-09'
source_filename: linqalpha-ai-preferences.yml
source_heading: AI Preferences
source_page: https://linqalpha.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LinqAlpha\naid: linqalpha\nurl: https://linqalpha.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: LinqAlpha will not train any AI models using your queries.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://linqalpha.com\n"
source_yaml_url: https://artifacts.apis.io/linqalpha/ai-preferences/linqalpha-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from LinqAlpha's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Financial Services
- Investment Research
- Artificial Intelligence
- Agents
- Market Data
- Stocks
- Economic Data
- SEC Filings
- RAG
- MCP
---
