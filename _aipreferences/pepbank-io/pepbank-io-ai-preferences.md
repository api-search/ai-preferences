---
api_specs:
- filename: pepbank-io-account-api-openapi.yml
  format: yaml
  label: PepBank Account API
  slug: pepbank-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepbank-io/openapi/pepbank-io-account-api-openapi.yml
- filename: pepbank-io-contribute-api-openapi.yml
  format: yaml
  label: PepBank Contribute API
  slug: pepbank-io-contribute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepbank-io/openapi/pepbank-io-contribute-api-openapi.yml
- filename: pepbank-io-evidence-api-openapi.yml
  format: yaml
  label: PepBank Evidence API
  slug: pepbank-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepbank-io/openapi/pepbank-io-evidence-api-openapi.yml
- filename: pepbank-io-exports-api-openapi.yml
  format: yaml
  label: PepBank Exports API
  slug: pepbank-io-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepbank-io/openapi/pepbank-io-exports-api-openapi.yml
- filename: pepbank-io-peptides-api-openapi.yml
  format: yaml
  label: PepBank Peptides API
  slug: pepbank-io-peptides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepbank-io/openapi/pepbank-io-peptides-api-openapi.yml
- filename: pepbank-io-records-api-openapi.yml
  format: yaml
  label: PepBank Records API
  slug: pepbank-io-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepbank-io/openapi/pepbank-io-records-api-openapi.yml
- filename: pepbank-io-sync-api-openapi.yml
  format: yaml
  label: PepBank Sync API
  slug: pepbank-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pepbank-io/openapi/pepbank-io-sync-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: scrape website pages for data instead of using the API or the MCP server
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You can use PepBank through AI apps that connect to our MCP server or API.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://pepbank.io/llms.txt
    x-probed: https://pepbank.io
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
name: PepBank
provenance_date: '2026-11-10'
provider_name: PepBank
provider_slug: pepbank-io
slug: pepbank-io-ai-preferences
source_date: '2026-11-10'
source_filename: pepbank-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://pepbank.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PepBank\naid: pepbank-io\nurl: https://pepbank.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You can use PepBank through AI apps that connect to our MCP server or API.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: scrape website pages for data instead of using the API or the MCP server\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://pepbank.io/llms.txt\n\
  \  x-probed: https://pepbank.io\n"
source_yaml_url: https://artifacts.apis.io/pepbank-io/ai-preferences/pepbank-io-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from PepBank's own page on 2026-11-10.
synthetic: false
tags:
- Peptides
- Research
- Database
- Biotechnology
- Free
---
