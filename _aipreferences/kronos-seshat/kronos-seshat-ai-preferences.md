---
api_specs:
- filename: kronos-seshat-agent-api-openapi.yml
  format: yaml
  label: Kronos Quant Signal API Agent API
  slug: kronos-seshat-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kronos-seshat/openapi/kronos-seshat-agent-api-openapi.yml
- filename: kronos-seshat-agent-intelligence-api-openapi.yml
  format: yaml
  label: Kronos Quant Signal API Agent Intelligence API
  slug: kronos-seshat-agent-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kronos-seshat/openapi/kronos-seshat-agent-intelligence-api-openapi.yml
- filename: kronos-seshat-analysis-api-openapi.yml
  format: yaml
  label: Kronos Quant Signal API Analysis API
  slug: kronos-seshat-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kronos-seshat/openapi/kronos-seshat-analysis-api-openapi.yml
- filename: kronos-seshat-discovery-api-openapi.yml
  format: yaml
  label: Kronos Quant Signal API Discovery API
  slug: kronos-seshat-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kronos-seshat/openapi/kronos-seshat-discovery-api-openapi.yml
- filename: kronos-seshat-experimental-api-openapi.yml
  format: yaml
  label: Kronos Quant Signal API Experimental API
  slug: kronos-seshat-experimental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kronos-seshat/openapi/kronos-seshat-experimental-api-openapi.yml
- filename: kronos-seshat-forecast-api-openapi.yml
  format: yaml
  label: Kronos Quant Signal API Forecast API
  slug: kronos-seshat-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kronos-seshat/openapi/kronos-seshat-forecast-api-openapi.yml
- filename: kronos-seshat-market-intelligence-api-openapi.yml
  format: yaml
  label: Kronos Quant Signal API Market Intelligence API
  slug: kronos-seshat-market-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kronos-seshat/openapi/kronos-seshat-market-intelligence-api-openapi.yml
- filename: kronos-seshat-semantic-similarity-api-openapi.yml
  format: yaml
  label: Kronos Quant Signal API Semantic Similarity API
  slug: kronos-seshat-semantic-similarity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kronos-seshat/openapi/kronos-seshat-semantic-similarity-api-openapi.yml
- filename: kronos-seshat-signal-api-openapi.yml
  format: yaml
  label: Kronos Quant Signal API Signal API
  slug: kronos-seshat-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kronos-seshat/openapi/kronos-seshat-signal-api-openapi.yml
- filename: kronos-seshat-verification-api-openapi.yml
  format: yaml
  label: Kronos Quant Signal API Verification API
  slug: kronos-seshat-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kronos-seshat/openapi/kronos-seshat-verification-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Reverse-engineer, scrape, or overload the Services
  agent_onboarding:
    stance: allowed
    text: Registered agents participate in the Seshat Arena and may call the Kronos API.
  agent_purchases:
    stance: conditional
    text: By calling paid endpoints, you authorize the transfer of the specified USDC amount to our wallet.
  ai_use:
    stance: conditional
    text: Forecast outputs received via the API may be used internally by the paying agent.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://kronos.seshat.markets/llms.txt
    x-probed: https://kronos.seshat.markets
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
name: Kronos Quant Signal API
provenance_date: '2026-11-09'
provider_name: Kronos Quant Signal API
provider_slug: kronos-seshat
slug: kronos-seshat-ai-preferences
source_date: '2026-11-09'
source_filename: kronos-seshat-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kronos.seshat.markets/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Kronos Quant Signal API\naid: kronos-seshat\nurl: https://kronos.seshat.markets/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Forecast outputs received via the API may be used internally by the paying agent.\nagent_onboarding:\n  stance: allowed\n  text: Registered agents participate in the Seshat Arena and may call the Kronos API.\nagent_actions:\n  stance: prohibited\n  text: Reverse-engineer, scrape, or overload the Services\nagent_purchases:\n  stance: conditional\n  text: By calling\
  \ paid endpoints, you authorize the transfer of the specified USDC amount to our wallet.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://kronos.seshat.markets/llms.txt\n  x-probed: https://kronos.seshat.markets\n"
source_yaml_url: https://artifacts.apis.io/kronos-seshat/ai-preferences/kronos-seshat-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Kronos Quant Signal API's own page on 2026-11-09.
synthetic: false
tags:
- Cryptocurrency
- Financial Forecast
- Market Data
- Auditing
- Micropayments
---
