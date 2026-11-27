---
api_specs:
- filename: farmdash-account-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Account API
  slug: farmdash-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-account-api-openapi.yml
- filename: farmdash-autopilot-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Autopilot API
  slug: farmdash-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-autopilot-api-openapi.yml
- filename: farmdash-delegation-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Delegation API
  slug: farmdash-delegation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-delegation-api-openapi.yml
- filename: farmdash-execution-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Execution API
  slug: farmdash-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-execution-api-openapi.yml
- filename: farmdash-executionauthority-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Execution Authority API
  slug: farmdash-executionauthority-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-executionauthority-api-openapi.yml
- filename: farmdash-history-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub History API
  slug: farmdash-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-history-api-openapi.yml
- filename: farmdash-intelligence-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Intelligence API
  slug: farmdash-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-intelligence-api-openapi.yml
- filename: farmdash-planning-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Planning API
  slug: farmdash-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-planning-api-openapi.yml
- filename: farmdash-proof-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Proof API
  slug: farmdash-proof-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-proof-api-openapi.yml
- filename: farmdash-reputation-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Reputation API
  slug: farmdash-reputation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-reputation-api-openapi.yml
- filename: farmdash-research-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Research API
  slug: farmdash-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-research-api-openapi.yml
- filename: farmdash-risk-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Risk API
  slug: farmdash-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-risk-api-openapi.yml
- filename: farmdash-session-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Session API
  slug: farmdash-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-session-api-openapi.yml
- filename: farmdash-strategy-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Strategy API
  slug: farmdash-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-strategy-api-openapi.yml
- filename: farmdash-swap-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Swap API
  slug: farmdash-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-swap-api-openapi.yml
- filename: farmdash-wallet-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Wallet API
  slug: farmdash-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-wallet-api-openapi.yml
- filename: farmdash-agent-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Agent API
  slug: farmdash-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-agent-api-openapi.yml
- filename: farmdash-payments-api-openapi.yml
  format: yaml
  label: FarmDash Agent Hub Payments API
  slug: farmdash-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farmdash/openapi/farmdash-payments-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Wallet-changing actions require local signing or explicitly configured bounded delegation.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Eligible exhausted routes can return a hard 402 with route-specific x402 one-off or upgrade options.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: https://www.farmdash.one/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.farmdash.one/llms.txt
    x-probed: https://www.farmdash.one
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
name: FarmDash.one
provenance_date: '2026-11-09'
provider_name: FarmDash.one
provider_slug: farmdash
slug: farmdash-ai-preferences
source_date: '2026-11-09'
source_filename: farmdash-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.farmdash.one/ai.txt
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: FarmDash.one\naid: farmdash\nurl: https://www.farmdash.one/ai.txt\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Wallet-changing actions require local signing or explicitly configured bounded delegation.\nagent_purchases:\n  stance: conditional\n  text: Eligible exhausted routes can return a hard 402 with route-specific x402 one-off or upgrade options.\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: https://www.farmdash.one/ai.txt\n  llms_txt_url: https://www.farmdash.one/llms.txt\n  x-probed: https://www.farmdash.one\n"
source_yaml_url: https://artifacts.apis.io/farmdash/ai-preferences/farmdash-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from FarmDash.one's own page on 2026-11-09.
synthetic: false
tags:
- DeFi
- DeFAI
- AI Agents
- MCP
- OpenAPI
- x402
- Blockchain
- Cryptocurrency
- airdrop tracking
- Developer Tools
- Agent Readiness
- Machine Payments
- Hyperliquid
- Wallet Intelligence
- zero custody
---
