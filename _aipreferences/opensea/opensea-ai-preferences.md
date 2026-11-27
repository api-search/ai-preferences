---
api_specs:
- filename: opensea-account-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Account Endpoints API
  slug: opensea-account-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-account-endpoints-api-openapi.yml
- filename: opensea-analytics-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Analytics Endpoints API
  slug: opensea-analytics-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-analytics-endpoints-api-openapi.yml
- filename: opensea-auth-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Auth Endpoints API
  slug: opensea-auth-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-auth-endpoints-api-openapi.yml
- filename: opensea-chain-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Chain Endpoints API
  slug: opensea-chain-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-chain-endpoints-api-openapi.yml
- filename: opensea-collection-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Collection Endpoints API
  slug: opensea-collection-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-collection-endpoints-api-openapi.yml
- filename: opensea-contract-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Contract Endpoints API
  slug: opensea-contract-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-contract-endpoints-api-openapi.yml
- filename: opensea-drops-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Drops Endpoints API
  slug: opensea-drops-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-drops-endpoints-api-openapi.yml
- filename: opensea-listing-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Listing Endpoints API
  slug: opensea-listing-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-listing-endpoints-api-openapi.yml
- filename: opensea-nft-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea NFT Endpoints API
  slug: opensea-nft-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-nft-endpoints-api-openapi.yml
- filename: opensea-offer-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Offer Endpoints API
  slug: opensea-offer-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-offer-endpoints-api-openapi.yml
- filename: opensea-order-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Order Endpoints API
  slug: opensea-order-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-order-endpoints-api-openapi.yml
- filename: opensea-search-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Search Endpoints API
  slug: opensea-search-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-search-endpoints-api-openapi.yml
- filename: opensea-swap-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Swap Endpoints API
  slug: opensea-swap-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-swap-endpoints-api-openapi.yml
- filename: opensea-token-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Token Endpoints API
  slug: opensea-token-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-token-endpoints-api-openapi.yml
- filename: opensea-tool-endpoints-beta-api-openapi.yml
  format: yaml
  label: OpenSea Tool Endpoints [Beta] API
  slug: opensea-tool-endpoints-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-tool-endpoints-beta-api-openapi.yml
- filename: opensea-transaction-endpoints-api-openapi.yml
  format: yaml
  label: OpenSea Transaction Endpoints API
  slug: opensea-transaction-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opensea/openapi/opensea-transaction-endpoints-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Not to employ automated tools (e.g., scrapers, bots, crawlers) to access, extract, or manipulate Platform data without authorization.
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.opensea.io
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
name: OpenSea
provenance_date: '2026-11-10'
provider_name: OpenSea
provider_slug: opensea
slug: opensea-ai-preferences
source_date: '2026-11-10'
source_filename: opensea-ai-preferences.yml
source_heading: AI Preferences
source_page: https://opensea.io/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: OpenSea\naid: opensea\nurl: https://opensea.io/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Not to employ automated tools (e.g., scrapers, bots, crawlers) to access, extract, or manipulate Platform\n    data without authorization.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://www.opensea.io\n"
source_yaml_url: https://artifacts.apis.io/opensea/ai-preferences/opensea-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from OpenSea's own page on 2026-11-10.
synthetic: false
tags:
- NFT
- Marketplace
- Web3
- Blockchain
- Trading
- Digital Assets
- A2A
- Ethereum
---
