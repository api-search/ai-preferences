---
api_specs:
- filename: gauntlet-prices-api-openapi.yml
  format: yaml
  label: Gauntlet Prices API
  slug: gauntlet-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gauntlet/openapi/gauntlet-prices-api-openapi.yml
- filename: gauntlet-system-api-openapi.yml
  format: yaml
  label: Gauntlet System API
  slug: gauntlet-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gauntlet/openapi/gauntlet-system-api-openapi.yml
- filename: gauntlet-tvl-api-openapi.yml
  format: yaml
  label: Gauntlet TVL API
  slug: gauntlet-tvl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gauntlet/openapi/gauntlet-tvl-api-openapi.yml
- filename: gauntlet-users-api-openapi.yml
  format: yaml
  label: Gauntlet Users API
  slug: gauntlet-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gauntlet/openapi/gauntlet-users-api-openapi.yml
- filename: gauntlet-vaults-api-openapi.yml
  format: yaml
  label: Gauntlet Vaults API
  slug: gauntlet-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gauntlet/openapi/gauntlet-vaults-api-openapi.yml
- filename: gauntlet-strategies-api-openapi.yml
  format: yaml
  label: Gauntlet Strategies API
  slug: gauntlet-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gauntlet/openapi/gauntlet-strategies-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Data Mining or Scraping . Activity that involves data mining, scraping, or similar data extraction methods used for gathering and extracting information from any of our Products.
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
    llms_txt_url: https://www.gauntlet.xyz/llms.txt
    x-probed: https://www.gauntlet.xyz
  train_ai:
    stance: allowed
    text: to create, develop, and enhance algorithms, machine learning inputs, and any other pertinent applications in connection with our provision of our Products
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Gauntlet
provenance_date: '2026-11-09'
provider_name: Gauntlet
provider_slug: gauntlet
slug: gauntlet-ai-preferences
source_date: '2026-11-09'
source_filename: gauntlet-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.gauntlet.xyz/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gauntlet\naid: gauntlet\nurl: https://www.gauntlet.xyz/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: to create, develop, and enhance algorithms, machine learning inputs, and any other pertinent applications\n    in connection with our provision of our Products\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Data Mining or Scraping . Activity that involves data mining, scraping, or similar data extraction methods\n    used for gathering and extracting\
  \ information from any of our Products.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.gauntlet.xyz/llms.txt\n  x-probed: https://www.gauntlet.xyz\n"
source_yaml_url: https://artifacts.apis.io/gauntlet/ai-preferences/gauntlet-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Gauntlet's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Crypto Data
- DeFi
- Risk Management
- Yield
- Vault
- Blockchain
- Web3
- Financial Modeling
---
