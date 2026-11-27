---
api_specs:
- filename: p2flux-api-cancellation-api-openapi.yml
  format: yaml
  label: P2Flux API Cancellation API
  slug: p2flux-api-cancellation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/p2flux-api/openapi/p2flux-api-cancellation-api-openapi.yml
- filename: p2flux-api-one-time-payments-api-openapi.yml
  format: yaml
  label: P2Flux API One-time payments API
  slug: p2flux-api-one-time-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/p2flux-api/openapi/p2flux-api-one-time-payments-api-openapi.yml
- filename: p2flux-api-recurring-payments-api-openapi.yml
  format: yaml
  label: P2Flux API Recurring payments API
  slug: p2flux-api-recurring-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/p2flux-api/openapi/p2flux-api-recurring-payments-api-openapi.yml
- filename: p2flux-api-refunds-api-openapi.yml
  format: yaml
  label: P2Flux API Refunds API
  slug: p2flux-api-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/p2flux-api/openapi/p2flux-api-refunds-api-openapi.yml
- filename: p2flux-api-service-api-openapi.yml
  format: yaml
  label: P2Flux API Service API
  slug: p2flux-api-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/p2flux-api/openapi/p2flux-api-service-api-openapi.yml
- filename: p2flux-api-subscriptions-api-openapi.yml
  format: yaml
  label: P2Flux API Subscriptions API
  slug: p2flux-api-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/p2flux-api/openapi/p2flux-api-subscriptions-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: The Services include software that lets a website or API ask automated clients, such as AI agents and crawlers, to pay for a request using the open x402 protocol.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://p2flux.com/llms.txt
    x-probed: https://p2flux.com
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
name: P2Flux API
provenance_date: '2026-11-10'
provider_name: P2Flux API
provider_slug: p2flux-api
slug: p2flux-api-ai-preferences
source_date: '2026-11-10'
source_filename: p2flux-api-ai-preferences.yml
source_heading: AI Preferences
source_page: https://p2flux.com/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: P2Flux API\naid: p2flux-api\nurl: https://p2flux.com/terms.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: allowed\n  text: The Services include software that lets a website or API ask automated clients, such as AI agents and crawlers,\n    to pay for a request using the open x402 protocol.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://p2flux.com/llms.txt\n  x-probed: https://p2flux.com\n"
source_yaml_url: https://artifacts.apis.io/p2flux-api/ai-preferences/p2flux-api-ai-preferences.yml
stated_fields:
- agent_purchases
summary_line: 1 quoted statement, read from P2Flux API's own page on 2026-11-10.
synthetic: false
tags:
- Payments
- Payment API
- Cryptocurrency
- Stablecoins
- USDC
- Base
- Recurring Payments
- Subscription
- Refunds
- Non-Custodial
---
