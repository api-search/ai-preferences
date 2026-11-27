---
api_specs:
- filename: assetfare-capabilities-api-openapi.yml
  format: yaml
  label: AssetFare Capabilities API
  slug: assetfare-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-capabilities-api-openapi.yml
- filename: assetfare-prepare-api-openapi.yml
  format: yaml
  label: AssetFare Prepare API
  slug: assetfare-prepare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-prepare-api-openapi.yml
- filename: assetfare-quote-api-openapi.yml
  format: yaml
  label: AssetFare Quote API
  slug: assetfare-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-quote-api-openapi.yml
- filename: assetfare-session-api-openapi.yml
  format: yaml
  label: AssetFare Session API
  slug: assetfare-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-session-api-openapi.yml
- filename: assetfare-status-api-openapi.yml
  format: yaml
  label: AssetFare Status API
  slug: assetfare-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-status-api-openapi.yml
- filename: assetfare-auth-api-openapi.yml
  format: yaml
  label: AssetFare Auth API
  slug: assetfare-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-auth-api-openapi.yml
- filename: assetfare-route-selection-api-openapi.yml
  format: yaml
  label: AssetFare Route Selection API
  slug: assetfare-route-selection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-route-selection-api-openapi.yml
- filename: assetfare-well-known-api-openapi.yml
  format: yaml
  label: AssetFare .well Known API
  slug: assetfare-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-well-known-api-openapi.yml
- filename: assetfare-app-store-api-openapi.yml
  format: yaml
  label: AssetFare App Store API
  slug: assetfare-app-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-app-store-api-openapi.yml
- filename: assetfare-events-api-openapi.yml
  format: yaml
  label: AssetFare Events API
  slug: assetfare-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-events-api-openapi.yml
- filename: assetfare-google-play-api-openapi.yml
  format: yaml
  label: AssetFare Google Play API
  slug: assetfare-google-play-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-google-play-api-openapi.yml
- filename: assetfare-jobs-api-openapi.yml
  format: yaml
  label: AssetFare Jobs API
  slug: assetfare-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/assetfare/openapi/assetfare-jobs-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The user or its agent independently verifies, signs, and submits every transaction.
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
    llms_txt_url: https://assetfare.dev/llms.txt
    x-probed: https://assetfare.dev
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
name: AssetFare
provenance_date: '2026-11-09'
provider_name: AssetFare
provider_slug: assetfare
slug: assetfare-ai-preferences
source_date: '2026-11-09'
source_filename: assetfare-ai-preferences.yml
source_heading: AI Preferences
source_page: https://assetfare.dev/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AssetFare\naid: assetfare\nurl: https://assetfare.dev/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: The user or its agent independently verifies, signs, and submits every transaction.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://assetfare.dev/llms.txt\n  x-probed: https://assetfare.dev\n"
source_yaml_url: https://artifacts.apis.io/assetfare/ai-preferences/assetfare-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AssetFare's own page on 2026-11-09.
synthetic: false
tags:
- AI Agents
- Asset Transfer
- Bridge
- Cross-Chain
- Non-Custodial
- Cryptocurrency
- Solana
- Base
- Arbitrum
- Robinhood Chain
- Optimism
- Ethereum
- OpenAPI
- MCP
- Agent Skills
---
