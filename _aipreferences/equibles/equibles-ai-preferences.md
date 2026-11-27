---
api_specs:
- filename: equibles-equibles-api-api-openapi.yml
  format: yaml
  label: Equibles Equibles API
  slug: equibles-equibles-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-equibles-api-api-openapi.yml
- filename: equibles-etfs-api-openapi.yml
  format: yaml
  label: Equibles Etfs API
  slug: equibles-etfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-etfs-api-openapi.yml
- filename: equibles-fda-api-openapi.yml
  format: yaml
  label: Equibles Fda API
  slug: equibles-fda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-fda-api-openapi.yml
- filename: equibles-funds-api-openapi.yml
  format: yaml
  label: Equibles Funds API
  slug: equibles-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-funds-api-openapi.yml
- filename: equibles-investment-advisers-api-openapi.yml
  format: yaml
  label: Equibles Investment Advisers API
  slug: equibles-investment-advisers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-investment-advisers-api-openapi.yml
- filename: equibles-ipos-api-openapi.yml
  format: yaml
  label: Equibles Ipos API
  slug: equibles-ipos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-ipos-api-openapi.yml
- filename: equibles-short-interest-api-openapi.yml
  format: yaml
  label: Equibles Short Interest API
  slug: equibles-short-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-short-interest-api-openapi.yml
- filename: equibles-short-volume-api-openapi.yml
  format: yaml
  label: Equibles Short Volume API
  slug: equibles-short-volume-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-short-volume-api-openapi.yml
- filename: equibles-stocks-api-openapi.yml
  format: yaml
  label: Equibles Stocks API
  slug: equibles-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equibles/openapi/equibles-stocks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape or crawl the website outside the API, MCP server, or another method we expressly provide;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Your website, software, or agent may use the Service programmatically, including through Pro's API and bulk-export features, to generate those user-facing displays and responses.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://equibles.com/llms.txt
    x-probed: https://equibles.com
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
name: Equibles
provenance_date: '2026-11-09'
provider_name: Equibles
provider_slug: equibles
slug: equibles-ai-preferences
source_date: '2026-11-09'
source_filename: equibles-ai-preferences.yml
source_heading: AI Preferences
source_page: https://equibles.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Equibles\naid: equibles\nurl: https://equibles.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Your website, software, or agent may use the Service programmatically, including through Pro's API and bulk-export\n    features, to generate those user-facing displays and responses.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape or crawl the website outside the API, MCP server, or another method we expressly provide;\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://equibles.com/llms.txt\n  x-probed: https://equibles.com\n"
source_yaml_url: https://artifacts.apis.io/equibles/ai-preferences/equibles-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Equibles's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Finance
- Data
- Stocks
---
