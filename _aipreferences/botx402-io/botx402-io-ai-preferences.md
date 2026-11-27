---
api_specs:
- filename: botx402-io-agent-api-openapi.yml
  format: yaml
  label: BotX402 Agent API
  slug: botx402-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botx402-io/openapi/botx402-io-agent-api-openapi.yml
- filename: botx402-io-base-address-balance-api-openapi.yml
  format: yaml
  label: BotX402 Base Address Balance API
  slug: botx402-io-base-address-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botx402-io/openapi/botx402-io-base-address-balance-api-openapi.yml
- filename: botx402-io-well-known-api-openapi.yml
  format: yaml
  label: BotX402 .well Known API
  slug: botx402-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/botx402-io/openapi/botx402-io-well-known-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Don't try to reverse-engineer the bots, scrape our outputs at scale, or impersonate another user.
  agent_onboarding:
    stance: allowed
    text: We expose every bot to autonomous agents via the x402 protocol
  agent_purchases:
    stance: allowed
    text: The agent reads the bot's payment requirements, signs an EIP-3009 authorization, and resends the request with a PAYMENT-SIGNATURE header.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://botx402.io/llms.txt
    x-probed: https://botx402.io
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
name: BotX402
provenance_date: '2026-11-09'
provider_name: BotX402
provider_slug: botx402-io
slug: botx402-io-ai-preferences
source_date: '2026-11-09'
source_filename: botx402-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://botx402.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BotX402\naid: botx402-io\nurl: https://botx402.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: We expose every bot to autonomous agents via the x402 protocol\nagent_actions:\n  stance: prohibited\n  text: Don't try to reverse-engineer the bots, scrape our outputs at scale, or impersonate another user.\nagent_purchases:\n  stance: allowed\n  text: The agent reads the bot's payment requirements, signs an EIP-3009 authorization, and resends\
  \ the request\n    with a PAYMENT-SIGNATURE header.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://botx402.io/llms.txt\n  x-probed: https://botx402.io\n"
source_yaml_url: https://artifacts.apis.io/botx402-io/ai-preferences/botx402-io-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from BotX402's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Pay-per-use
- Bots
- Business
- Automation
- SaaS-alternative
---
