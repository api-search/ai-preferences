---
api_specs:
- filename: wealth-x-dossiers-api-openapi.yml
  format: yaml
  label: Wealth-X Dossiers API
  slug: wealth-x-dossiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealth-x/openapi/wealth-x-dossiers-api-openapi.yml
- filename: wealth-x-reference-api-openapi.yml
  format: yaml
  label: Wealth-X Reference API
  slug: wealth-x-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealth-x/openapi/wealth-x-reference-api-openapi.yml
- filename: wealth-x-search-api-openapi.yml
  format: yaml
  label: Wealth-X Search API
  slug: wealth-x-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wealth-x/openapi/wealth-x-search-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: harvest, scrape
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
    llms_txt_url: https://www.wealthx.com/llms.txt
    x-probed: https://www.wealthx.com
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
name: Wealth-X
provenance_date: '2026-11-10'
provider_name: Wealth-X
provider_slug: wealth-x
slug: wealth-x-ai-preferences
source_date: '2026-11-10'
source_filename: wealth-x-ai-preferences.yml
source_heading: AI Preferences
source_page: https://altrata.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wealth-X\naid: wealth-x\nurl: https://altrata.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: harvest, scrape\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.wealthx.com/llms.txt\n  x-probed: https://www.wealthx.com\n"
source_yaml_url: https://artifacts.apis.io/wealth-x/ai-preferences/wealth-x-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Wealth-X's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Wealth Intelligence
- Data
- UHNW
- Prospecting
- Financial Services
- CRM
- People Data
- Altrata
- GraphQL
- MCP
- Wealth Screening
---
