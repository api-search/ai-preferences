---
api_specs:
- filename: agentcard-identity-verification-api-openapi.yml
  format: yaml
  label: Agentcard Identity verification API
  slug: agentcard-identity-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-identity-verification-api-openapi.yml
- filename: agentcard-member-cards-api-openapi.yml
  format: yaml
  label: Agentcard Member cards API
  slug: agentcard-member-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-member-cards-api-openapi.yml
- filename: agentcard-purchase-api-openapi.yml
  format: yaml
  label: Agentcard Purchase API
  slug: agentcard-purchase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-purchase-api-openapi.yml
- filename: agentcard-authentication-api-openapi.yml
  format: yaml
  label: Agentcard Authentication API
  slug: agentcard-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-authentication-api-openapi.yml
- filename: agentcard-cards-api-openapi.yml
  format: yaml
  label: Agentcard Cards API
  slug: agentcard-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-cards-api-openapi.yml
- filename: agentcard-company-wallet-api-openapi.yml
  format: yaml
  label: Agentcard Company wallet API
  slug: agentcard-company-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-company-wallet-api-openapi.yml
- filename: agentcard-connect-api-openapi.yml
  format: yaml
  label: Agentcard Connect API
  slug: agentcard-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-connect-api-openapi.yml
- filename: agentcard-transactions-api-openapi.yml
  format: yaml
  label: Agentcard Transactions API
  slug: agentcard-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-transactions-api-openapi.yml
- filename: agentcard-user-balance-api-openapi.yml
  format: yaml
  label: Agentcard User balance API
  slug: agentcard-user-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-user-balance-api-openapi.yml
- filename: agentcard-users-api-openapi.yml
  format: yaml
  label: Agentcard Users API
  slug: agentcard-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-users-api-openapi.yml
- filename: agentcard-wallet-transfers-api-openapi.yml
  format: yaml
  label: Agentcard Wallet transfers API
  slug: agentcard-wallet-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentcard/openapi/agentcard-wallet-transfers-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated means exceeding reasonable use
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: Agentcard provides single-use virtual Visa cards designed for use by AI agents on behalf of a verified human account owner.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.agentcard.sh/llms.txt
    x-probed: https://www.agentcard.sh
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
name: Agentcard
provenance_date: '2026-11-09'
provider_name: Agentcard
provider_slug: agentcard
slug: agentcard-ai-preferences
source_date: '2026-11-09'
source_filename: agentcard-ai-preferences.yml
source_heading: AI Preferences
source_page: https://agentcard.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Agentcard\naid: agentcard\nurl: https://agentcard.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated means exceeding reasonable use\nagent_purchases:\n  stance: allowed\n  text: Agentcard provides single-use virtual Visa cards designed for use by AI agents on behalf of a verified human\n    account owner.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.agentcard.sh/llms.txt\n  x-probed: https://www.agentcard.sh\n"
source_yaml_url: https://artifacts.apis.io/agentcard/ai-preferences/agentcard-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from Agentcard's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Payments
- Virtual Cards
- Card Issuing
- AI Agents
- Agentic Commerce
- MCP
- Fintech
- Wallets
- Visa
- A2A
---
