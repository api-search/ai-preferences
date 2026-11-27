---
api_specs:
- filename: fordefi-address-book-api-openapi.yml
  format: yaml
  label: Fordefi Address Book API
  slug: fordefi-address-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-address-book-api-openapi.yml
- filename: fordefi-assets-api-openapi.yml
  format: yaml
  label: Fordefi Assets API
  slug: fordefi-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-assets-api-openapi.yml
- filename: fordefi-audit-log-api-openapi.yml
  format: yaml
  label: Fordefi Audit Log API
  slug: fordefi-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-audit-log-api-openapi.yml
- filename: fordefi-authorization-tokens-api-openapi.yml
  format: yaml
  label: Fordefi Authorization Tokens API
  slug: fordefi-authorization-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-authorization-tokens-api-openapi.yml
- filename: fordefi-batch-transactions-api-openapi.yml
  format: yaml
  label: Fordefi Batch Transactions API
  slug: fordefi-batch-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-batch-transactions-api-openapi.yml
- filename: fordefi-blockchains-api-openapi.yml
  format: yaml
  label: Fordefi Blockchains API
  slug: fordefi-blockchains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-blockchains-api-openapi.yml
- filename: fordefi-enclave-keys-api-openapi.yml
  format: yaml
  label: Fordefi Enclave Keys API
  slug: fordefi-enclave-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-enclave-keys-api-openapi.yml
- filename: fordefi-end-users-api-openapi.yml
  format: yaml
  label: Fordefi End Users API
  slug: fordefi-end-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-end-users-api-openapi.yml
- filename: fordefi-exports-api-openapi.yml
  format: yaml
  label: Fordefi Exports API
  slug: fordefi-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-exports-api-openapi.yml
- filename: fordefi-organizations-api-openapi.yml
  format: yaml
  label: Fordefi Organizations API
  slug: fordefi-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-organizations-api-openapi.yml
- filename: fordefi-swaps-api-openapi.yml
  format: yaml
  label: Fordefi Swaps API
  slug: fordefi-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-swaps-api-openapi.yml
- filename: fordefi-transactions-api-openapi.yml
  format: yaml
  label: Fordefi Transactions API
  slug: fordefi-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-transactions-api-openapi.yml
- filename: fordefi-user-groups-api-openapi.yml
  format: yaml
  label: Fordefi User Groups API
  slug: fordefi-user-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-user-groups-api-openapi.yml
- filename: fordefi-users-api-openapi.yml
  format: yaml
  label: Fordefi Users API
  slug: fordefi-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-users-api-openapi.yml
- filename: fordefi-vault-groups-api-openapi.yml
  format: yaml
  label: Fordefi Vault Groups API
  slug: fordefi-vault-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-vault-groups-api-openapi.yml
- filename: fordefi-vaults-api-openapi.yml
  format: yaml
  label: Fordefi Vaults API
  slug: fordefi-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-vaults-api-openapi.yml
- filename: fordefi-webhooks-api-openapi.yml
  format: yaml
  label: Fordefi Webhooks API
  slug: fordefi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fordefi/openapi/fordefi-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: or otherwise access Fordefi Materials via any automated process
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
    x-probed: https://fordefi.com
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
name: Fordefi
provenance_date: '2026-11-09'
provider_name: Fordefi
provider_slug: fordefi
slug: fordefi-ai-preferences
source_date: '2026-11-09'
source_filename: fordefi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fordefi.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fordefi\naid: fordefi\nurl: https://fordefi.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: or otherwise access Fordefi Materials via any automated process\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://fordefi.com\n"
source_yaml_url: https://artifacts.apis.io/fordefi/ai-preferences/fordefi-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Fordefi's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Security
- Cryptocurrency
- Digital Assets
- Wallets
- Custody
- Blockchain
- DeFi
- MPC
- Payments
---
