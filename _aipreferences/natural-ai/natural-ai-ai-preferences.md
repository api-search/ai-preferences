---
api_specs:
- filename: natural-ai-agent-keys-api-openapi.yml
  format: yaml
  label: Natural AI Agent Keys API
  slug: natural-ai-agent-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-agent-keys-api-openapi.yml
- filename: natural-ai-agents-api-openapi.yml
  format: yaml
  label: Natural AI Agents API
  slug: natural-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-agents-api-openapi.yml
- filename: natural-ai-api-keys-api-openapi.yml
  format: yaml
  label: Natural AI API Keys API
  slug: natural-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-api-keys-api-openapi.yml
- filename: natural-ai-approvals-api-openapi.yml
  format: yaml
  label: Natural AI Approvals API
  slug: natural-ai-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-approvals-api-openapi.yml
- filename: natural-ai-customers-api-openapi.yml
  format: yaml
  label: Natural AI Customers API
  slug: natural-ai-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-customers-api-openapi.yml
- filename: natural-ai-events-api-openapi.yml
  format: yaml
  label: Natural AI Events API
  slug: natural-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-events-api-openapi.yml
- filename: natural-ai-external-accounts-api-openapi.yml
  format: yaml
  label: Natural AI External Accounts API
  slug: natural-ai-external-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-external-accounts-api-openapi.yml
- filename: natural-ai-invitations-api-openapi.yml
  format: yaml
  label: Natural AI Invitations API
  slug: natural-ai-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-invitations-api-openapi.yml
- filename: natural-ai-parties-api-openapi.yml
  format: yaml
  label: Natural AI Parties API
  slug: natural-ai-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-parties-api-openapi.yml
- filename: natural-ai-payments-api-openapi.yml
  format: yaml
  label: Natural AI Payments API
  slug: natural-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-payments-api-openapi.yml
- filename: natural-ai-transactions-api-openapi.yml
  format: yaml
  label: Natural AI Transactions API
  slug: natural-ai-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-transactions-api-openapi.yml
- filename: natural-ai-transfers-api-openapi.yml
  format: yaml
  label: Natural AI Transfers API
  slug: natural-ai-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-transfers-api-openapi.yml
- filename: natural-ai-wallets-api-openapi.yml
  format: yaml
  label: Natural AI Wallets API
  slug: natural-ai-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-wallets-api-openapi.yml
- filename: natural-ai-webhooks-api-openapi.yml
  format: yaml
  label: Natural AI Webhooks API
  slug: natural-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-webhooks-api-openapi.yml
- filename: natural-ai-payment-requests-api-openapi.yml
  format: yaml
  label: Natural AI Payment Requests API
  slug: natural-ai-payment-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/natural-ai/openapi/natural-ai-payment-requests-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You, and not Natural, are responsible for ensuring that Your Agents lawfully and correctly Transact.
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
    llms_txt_url: https://www.natural.com/llms.txt
    x-probed: https://www.natural.com
  train_ai:
    stance: prohibited
    text: You must not use any Natural Data or Natural Confidential Information to create, improve, train, or enhance Your or any third party's machine learning or artificial intelligence models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Natural AI
provenance_date: '2026-11-10'
provider_name: Natural AI
provider_slug: natural-ai
slug: natural-ai-ai-preferences
source_date: '2026-11-10'
source_filename: natural-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.natural.com/nsa
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Natural AI\naid: natural-ai\nurl: https://www.natural.com/nsa\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: You must not use any Natural Data or Natural Confidential Information to create, improve, train, or enhance\n    Your or any third party's machine learning or artificial intelligence models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You, and not Natural, are responsible for ensuring that Your Agents lawfully and\
  \ correctly Transact.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.natural.com/llms.txt\n  x-probed: https://www.natural.com\n"
source_yaml_url: https://artifacts.apis.io/natural-ai/ai-preferences/natural-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Natural AI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Payments
- Agents
- Fintech
- Money Movement
- Wallets
- Agentic Payments
- MCP
---
