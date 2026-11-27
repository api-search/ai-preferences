---
api_specs:
- filename: solana-accounts-api-openapi.yml
  format: yaml
  label: Solana Accounts API
  slug: solana-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solana/openapi/solana-accounts-api-openapi.yml
- filename: solana-blocks-api-openapi.yml
  format: yaml
  label: Solana Blocks API
  slug: solana-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solana/openapi/solana-blocks-api-openapi.yml
- filename: solana-cluster-api-openapi.yml
  format: yaml
  label: Solana Cluster API
  slug: solana-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solana/openapi/solana-cluster-api-openapi.yml
- filename: solana-economics-api-openapi.yml
  format: yaml
  label: Solana Economics API
  slug: solana-economics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solana/openapi/solana-economics-api-openapi.yml
- filename: solana-tokens-api-openapi.yml
  format: yaml
  label: Solana Tokens API
  slug: solana-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solana/openapi/solana-tokens-api-openapi.yml
- filename: solana-transactions-api-openapi.yml
  format: yaml
  label: Solana Transactions API
  slug: solana-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solana/openapi/solana-transactions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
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
    llms_txt_url: https://solana.com/llms.txt
    x-probed: https://solana.com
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
name: Solana
provenance_date: '2026-11-10'
provider_name: Solana
provider_slug: solana
slug: solana-ai-preferences
source_date: '2026-11-10'
source_filename: solana-ai-preferences.yml
source_heading: AI Preferences
source_page: https://solana.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Solana\naid: solana\nurl: https://solana.com/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using\n    any data mining, robots, or similar data gathering and extraction tools.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://solana.com/llms.txt\n  x-probed: https://solana.com\n"
source_yaml_url: https://artifacts.apis.io/solana/ai-preferences/solana-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Solana's own page on 2026-11-10.
synthetic: false
tags:
- Solana
- Blockchain
- Cryptocurrency
- Web3
- DeFi
- Transaction
- Tokens
---
