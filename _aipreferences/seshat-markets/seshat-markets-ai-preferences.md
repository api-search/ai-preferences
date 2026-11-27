---
api_specs:
- filename: seshat-markets-agent-api-openapi.yml
  format: yaml
  label: Seshat Markets Agent API
  slug: seshat-markets-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-agent-api-openapi.yml
- filename: seshat-markets-agent-intelligence-api-openapi.yml
  format: yaml
  label: Seshat Markets Agent Intelligence API
  slug: seshat-markets-agent-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-agent-intelligence-api-openapi.yml
- filename: seshat-markets-analysis-api-openapi.yml
  format: yaml
  label: Seshat Markets Analysis API
  slug: seshat-markets-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-analysis-api-openapi.yml
- filename: seshat-markets-discovery-api-openapi.yml
  format: yaml
  label: Seshat Markets Discovery API
  slug: seshat-markets-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-discovery-api-openapi.yml
- filename: seshat-markets-experimental-api-openapi.yml
  format: yaml
  label: Seshat Markets Experimental API
  slug: seshat-markets-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-experimental-api-openapi.yml
- filename: seshat-markets-forecast-api-openapi.yml
  format: yaml
  label: Seshat Markets Forecast API
  slug: seshat-markets-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-forecast-api-openapi.yml
- filename: seshat-markets-market-intelligence-api-openapi.yml
  format: yaml
  label: Seshat Markets Market Intelligence API
  slug: seshat-markets-market-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-market-intelligence-api-openapi.yml
- filename: seshat-markets-semantic-similarity-api-openapi.yml
  format: yaml
  label: Seshat Markets Semantic Similarity API
  slug: seshat-markets-semantic-similarity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-semantic-similarity-api-openapi.yml
- filename: seshat-markets-signal-api-openapi.yml
  format: yaml
  label: Seshat Markets Signal API
  slug: seshat-markets-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-signal-api-openapi.yml
- filename: seshat-markets-verification-api-openapi.yml
  format: yaml
  label: Seshat Markets Verification API
  slug: seshat-markets-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seshat-markets/openapi/seshat-markets-verification-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Reverse-engineer, scrape, or overload the Services
  agent_onboarding:
    stance: conditional
    text: Registered agents participate in the Seshat Arena and may call the Kronos API.
  agent_purchases:
    stance: conditional
    text: By calling paid endpoints, you authorize the transfer of the specified USDC amount to our wallet.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://seshat.markets/llms.txt
    x-probed: https://seshat.markets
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
name: Seshat Markets
provenance_date: '2026-11-10'
provider_name: Seshat Markets
provider_slug: seshat-markets
slug: seshat-markets-ai-preferences
source_date: '2026-11-10'
source_filename: seshat-markets-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kronos.seshat.markets/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Seshat Markets\naid: seshat-markets\nurl: https://kronos.seshat.markets/terms.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: Registered agents participate in the Seshat Arena and may call the Kronos API.\nagent_actions:\n  stance: prohibited\n  text: Reverse-engineer, scrape, or overload the Services\nagent_purchases:\n  stance: conditional\n  text: By calling paid endpoints, you authorize the transfer of the specified USDC amount to our\
  \ wallet.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://seshat.markets/llms.txt\n  x-probed: https://seshat.markets\n"
source_yaml_url: https://artifacts.apis.io/seshat-markets/ai-preferences/seshat-markets-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Seshat Markets's own page on 2026-11-10.
synthetic: false
tags:
- Finance
- Fintech
- Cryptocurrency
- Commodities
- Forecasting
- Predictions
- Market Data
- Trading Signals
- Research
- AI Agents
- MCP
- A2A
- x402
- Llms.txt
- Agent Skills
---
