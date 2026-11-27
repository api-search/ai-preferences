---
api_specs:
- filename: tether-api-keys-api-openapi.yml
  format: yaml
  label: Tether API Keys API
  slug: tether-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tether/openapi/tether-api-keys-api-openapi.yml
- filename: tether-chains-api-openapi.yml
  format: yaml
  label: Tether Chains API
  slug: tether-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tether/openapi/tether-chains-api-openapi.yml
- filename: tether-health-api-openapi.yml
  format: yaml
  label: Tether Health API
  slug: tether-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tether/openapi/tether-health-api-openapi.yml
- filename: tether-token-balances-api-openapi.yml
  format: yaml
  label: Tether Token Balances API
  slug: tether-token-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tether/openapi/tether-token-balances-api-openapi.yml
- filename: tether-token-transfers-api-openapi.yml
  format: yaml
  label: Tether Token Transfers API
  slug: tether-token-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tether/openapi/tether-token-transfers-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using, or permitting, authorising or attempting the use of, any (i) “robot”, “bot”, “spider”, “scraper” or other automated device, program, tool, algorithm, code, process, or methodology to access, obtain, copy, monitor, or republish any portion of the Site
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
    x-probed: https://tether.io
  train_ai:
    stance: prohibited
    text: You shall not conduct, facilitate, authorise or permit any text or data mining or web scraping in relation to our Site
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Tether
provenance_date: '2026-11-10'
provider_name: Tether
provider_slug: tether
slug: tether-ai-preferences
source_date: '2026-11-10'
source_filename: tether-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tether.io/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tether\naid: tether\nurl: https://tether.io/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You shall not conduct, facilitate, authorise or permit any text or data mining or web scraping in relation\n    to our Site\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using, or permitting, authorising or attempting the use of, any (i) “robot”, “bot”, “spider”, “scraper”\n    or other automated device, program, tool, algorithm, code, process, or\
  \ methodology to access, obtain, copy,\n    monitor, or republish any portion of the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://tether.io\n"
source_yaml_url: https://artifacts.apis.io/tether/ai-preferences/tether-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Tether's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Stablecoins
- Cryptocurrency
- Blockchain
- Wallets
- Digital Assets
- Payments
- Self-Custody
- Multi-Chain
- Agents
- MCP
- Open Source
- Stablecoin Issuance
---
