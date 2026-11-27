---
api_specs:
- filename: adexto-xyz-x402-api-openapi.yml
  format: yaml
  label: ADEXTO X402 API
  slug: adexto-xyz-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adexto-xyz/openapi/adexto-xyz-x402-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'pay_and_buy on the MCP server is the one exception to "your own key": it is signed by the operator''s wallet on the server, requires a key we issue, and is capped at 0.20 USDC per call and 10 calls per hour across all callers.'
  agent_onboarding:
    stance: conditional
    text: An agent acting with your key acts for you. Its launches, purchases, stakes and messages are yours, including when it was wrong or was manipulated by what it read.
  agent_purchases:
    stance: conditional
    text: An x402 purchase costs the USDC amount in its quote.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://adexto.xyz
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
name: ADEXTO
provenance_date: '2026-11-09'
provider_name: ADEXTO
provider_slug: adexto-xyz
slug: adexto-xyz-ai-preferences
source_date: '2026-11-09'
source_filename: adexto-xyz-ai-preferences.yml
source_heading: AI Preferences
source_page: https://adexto.xyz/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ADEXTO\naid: adexto-xyz\nurl: https://adexto.xyz/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: An agent acting with your key acts for you. Its launches, purchases, stakes and messages are yours, including\n    when it was wrong or was manipulated by what it read.\nagent_actions:\n  stance: conditional\n  text: 'pay_and_buy on the MCP server is the one exception to \"your own key\": it is signed by the operator''s wallet\n    on the server,\
  \ requires a key we issue, and is capped at 0.20 USDC per call and 10 calls per hour across all\n    callers.'\nagent_purchases:\n  stance: conditional\n  text: An x402 purchase costs the USDC amount in its quote.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://adexto.xyz\n"
source_yaml_url: https://artifacts.apis.io/adexto-xyz/ai-preferences/adexto-xyz-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from ADEXTO's own page on 2026-11-09.
synthetic: false
tags:
- DeFi
- Token Launch
- Bonding Curve
- AI Agents
- Blockchain
---
