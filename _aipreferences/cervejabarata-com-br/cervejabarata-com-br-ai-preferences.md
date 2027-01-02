---
api_specs:
- filename: cervejabarata-com-br-datasets-api-openapi.yml
  format: yaml
  label: Cerveja Barata Datasets API
  slug: cervejabarata-com-br-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cervejabarata-com-br/openapi/cervejabarata-com-br-datasets-api-openapi.yml
- filename: cervejabarata-com-br-mcp-api-openapi.yml
  format: yaml
  label: Cerveja Barata MCP API
  slug: cervejabarata-com-br-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cervejabarata-com-br/openapi/cervejabarata-com-br-mcp-api-openapi.yml
- filename: cervejabarata-com-br-public-api-openapi.yml
  format: yaml
  label: Cerveja Barata Public API
  slug: cervejabarata-com-br-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cervejabarata-com-br/openapi/cervejabarata-com-br-public-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The API and the MCP server are for reasonable use, with request limits. We may block abusive use.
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
    content_signals: true
    llms_txt_url: https://cervejabarata.com.br/llms.txt
    x-probed: https://cervejabarata.com.br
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
name: Cerveja Barata
provenance_date: '2026-11-09'
provider_name: Cerveja Barata
provider_slug: cervejabarata-com-br
slug: cervejabarata-com-br-ai-preferences
source_date: '2026-11-09'
source_filename: cervejabarata-com-br-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cervejabarata.com.br/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cerveja Barata\naid: cervejabarata-com-br\nurl: https://cervejabarata.com.br/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: The API and the MCP server are for reasonable use, with request limits. We may block abusive use.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://cervejabarata.com.br/llms.txt\n\
  \  x-probed: https://cervejabarata.com.br\n"
source_yaml_url: https://artifacts.apis.io/cervejabarata-com-br/ai-preferences/cervejabarata-com-br-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Cerveja Barata's own page on 2026-11-09.
synthetic: false
tags:
- Beer
- Price Comparison
- Brazil
- Salvador
- Lauro DE Freitas
---
