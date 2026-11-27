---
api_specs:
- filename: bykaranteli-x402-api-openapi.yml
  format: yaml
  label: ByKaranteli X402 API
  slug: bykaranteli-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bykaranteli/openapi/bykaranteli-x402-api-openapi.yml
- filename: bykaranteli-public-api-openapi.yml
  format: yaml
  label: ByKaranteli Public API
  slug: bykaranteli-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bykaranteli/openapi/bykaranteli-public-api-openapi.yml
- filename: bykaranteli-public-api-openapi.yml
  format: yaml
  label: ByKaranteli Public API
  slug: bykaranteli-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bykaranteli/openapi/bykaranteli-public-api-openapi.yml
- filename: bykaranteli-series-api-openapi.yml
  format: yaml
  label: ByKaranteli Series API
  slug: bykaranteli-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bykaranteli/openapi/bykaranteli-series-api-openapi.yml
- filename: bykaranteli-usage-api-openapi.yml
  format: yaml
  label: ByKaranteli Usage API
  slug: bykaranteli-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bykaranteli/openapi/bykaranteli-usage-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use the documented API for automated access, and stay within its published rate limits.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: An AI assistant, agent or script that reads the API or the MCP server acts for the person who runs it, and that person is bound by these terms.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://bykaranteli.com/llms.txt
    x-probed: https://www.bykaranteli.com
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
name: ByKaranteli
provenance_date: '2026-11-09'
provider_name: ByKaranteli
provider_slug: bykaranteli
slug: bykaranteli-ai-preferences
source_date: '2026-11-09'
source_filename: bykaranteli-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bykaranteli.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ByKaranteli\naid: bykaranteli\nurl: https://bykaranteli.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: An AI assistant, agent or script that reads the API or the MCP server acts for the person who runs it, and\n    that person is bound by these terms.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use the documented API for automated access, and stay within its published rate limits.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://bykaranteli.com/llms.txt\n  x-probed: https://www.bykaranteli.com\n"
source_yaml_url: https://artifacts.apis.io/bykaranteli/ai-preferences/bykaranteli-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from ByKaranteli's own page on 2026-11-09.
synthetic: false
tags:
- Cryptocurrency
- Crypto Derivatives
- Market Data
- Funding Rates
- Open Interest
- Liquidations
- Options
- ETF Flows
- Financial Data
- MCP
- x402
- Agents
---
