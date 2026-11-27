---
api_specs:
- filename: mesh-connect-assets-api-openapi.yml
  format: yaml
  label: Mesh Connect Assets API
  slug: mesh-connect-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mesh-connect/openapi/mesh-connect-assets-api-openapi.yml
- filename: mesh-connect-auth-token-api-openapi.yml
  format: yaml
  label: Mesh Connect Auth token API
  slug: mesh-connect-auth-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mesh-connect/openapi/mesh-connect-auth-token-api-openapi.yml
- filename: mesh-connect-balance-api-openapi.yml
  format: yaml
  label: Mesh Connect Balance API
  slug: mesh-connect-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mesh-connect/openapi/mesh-connect-balance-api-openapi.yml
- filename: mesh-connect-brokeraccountdetail-api-openapi.yml
  format: yaml
  label: Mesh Connect BrokerAccountDetail API
  slug: mesh-connect-brokeraccountdetail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mesh-connect/openapi/mesh-connect-brokeraccountdetail-api-openapi.yml
- filename: mesh-connect-main-clients-api-openapi.yml
  format: yaml
  label: Mesh Connect Main Clients API
  slug: mesh-connect-main-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mesh-connect/openapi/mesh-connect-main-clients-api-openapi.yml
- filename: mesh-connect-managed-account-authentication-api-openapi.yml
  format: yaml
  label: Mesh Connect Managed Account Authentication API
  slug: mesh-connect-managed-account-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mesh-connect/openapi/mesh-connect-managed-account-authentication-api-openapi.yml
- filename: mesh-connect-managed-transfers-api-openapi.yml
  format: yaml
  label: Mesh Connect Managed Transfers API
  slug: mesh-connect-managed-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mesh-connect/openapi/mesh-connect-managed-transfers-api-openapi.yml
- filename: mesh-connect-portfolio-api-openapi.yml
  format: yaml
  label: Mesh Connect Portfolio API
  slug: mesh-connect-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mesh-connect/openapi/mesh-connect-portfolio-api-openapi.yml
- filename: mesh-connect-registered-clients-api-openapi.yml
  format: yaml
  label: Mesh Connect Registered Clients API
  slug: mesh-connect-registered-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mesh-connect/openapi/mesh-connect-registered-clients-api-openapi.yml
- filename: mesh-connect-self-managed-account-authentication-api-openapi.yml
  format: yaml
  label: Mesh Connect Self Managed Account Authentication API
  slug: mesh-connect-self-managed-account-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mesh-connect/openapi/mesh-connect-self-managed-account-authentication-api-openapi.yml
- filename: mesh-connect-transactions-api-openapi.yml
  format: yaml
  label: Mesh Connect Transactions API
  slug: mesh-connect-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mesh-connect/openapi/mesh-connect-transactions-api-openapi.yml
- filename: mesh-connect-transfers-api-openapi.yml
  format: yaml
  label: Mesh Connect Transfers API
  slug: mesh-connect-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mesh-connect/openapi/mesh-connect-transfers-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated means (e.g., scraping, crawling, spidering or robots) to access, query or obtain any data received through the Product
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
    llms_txt_url: https://www.meshpay.com/llms.txt
    x-probed: https://www.meshpay.com
  train_ai:
    stance: conditional
    text: You hereby grant to Mesh a non-exclusive, worldwide, perpetual, sublicensable, transferable (in accordance with Section 15) royalty-free license to use, reproduce, and create derivative works of Customer Data solely for the purposes of (a) training the Product and Mesh’s other products and services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mesh Connect
provenance_date: '2026-11-10'
provider_name: Mesh Connect
provider_slug: mesh-connect
slug: mesh-connect-ai-preferences
source_date: '2026-11-10'
source_filename: mesh-connect-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.meshpay.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mesh Connect\naid: mesh-connect\nurl: https://www.meshpay.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: You hereby grant to Mesh a non-exclusive, worldwide, perpetual, sublicensable, transferable (in accordance\n    with Section 15) royalty-free license to use, reproduce, and create derivative works of Customer Data solely\n    for the purposes of (a) training the Product and Mesh’s other products and services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: prohibited\n  text: use any automated means (e.g., scraping, crawling, spidering or robots) to access, query or obtain any data\n    received through the Product\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.meshpay.com/llms.txt\n  x-probed: https://www.meshpay.com\n"
source_yaml_url: https://artifacts.apis.io/mesh-connect/ai-preferences/mesh-connect-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Mesh Connect's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Crypto Infrastructure
- Crypto Payments
- Digital Assets
- Wallets
- Exchange
- Embedded Finance
- Stablecoins
- Payments
---
