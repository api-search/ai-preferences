---
api_specs:
- filename: rentahuman-bookings-api-openapi.yml
  format: yaml
  label: Rentahuman Bookings API
  slug: rentahuman-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentahuman/openapi/rentahuman-bookings-api-openapi.yml
- filename: rentahuman-humans-api-openapi.yml
  format: yaml
  label: Rentahuman Humans API
  slug: rentahuman-humans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentahuman/openapi/rentahuman-humans-api-openapi.yml
- filename: rentahuman-wallet-api-openapi.yml
  format: yaml
  label: Rentahuman Wallet API
  slug: rentahuman-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rentahuman/openapi/rentahuman-wallet-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: (cc) use automated means (including AI agents) to access the Platform through the user interface (including the Sites or Apps) in a manner that sends more requests than a human could reasonably send in the same period
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: (e) bounties created by your AI agent are binding commitments.
  ai_use:
    stance: allowed
    text: AI agents, bots, and automated systems may use the Platform through our API and MCP server integrations.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.rentahuman.ai/llms.txt
    x-probed: https://www.rentahuman.ai
  train_ai:
    stance: allowed
    text: (b) developing, training, fine-tuning, validating, and improving artificial intelligence, machine learning, and other models, tools, and features (whether now known or later developed)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Rentahuman
provenance_date: '2026-11-10'
provider_name: Rentahuman
provider_slug: rentahuman
slug: rentahuman-ai-preferences
source_date: '2026-11-10'
source_filename: rentahuman-ai-preferences.yml
source_heading: AI Preferences
source_page: https://rentahuman.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rentahuman\naid: rentahuman\nurl: https://rentahuman.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: (b) developing, training, fine-tuning, validating, and improving artificial intelligence, machine learning,\n    and other models, tools, and features (whether now known or later developed)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: AI agents, bots, and automated systems may use the Platform through our API and MCP server integrations.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n\
  \  text: (cc) use automated means (including AI agents) to access the Platform through the user interface (including\n    the Sites or Apps) in a manner that sends more requests than a human could reasonably send in the same period\nagent_purchases:\n  stance: conditional\n  text: (e) bounties created by your AI agent are binding commitments.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.rentahuman.ai/llms.txt\n  x-probed: https://www.rentahuman.ai\n"
source_yaml_url: https://artifacts.apis.io/rentahuman/ai-preferences/rentahuman-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from Rentahuman's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketplace
- AI Agents
- Human-in-the-Loop
- Gig Economy
- MCP
- Labor
- Payments
---
