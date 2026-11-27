---
api_specs:
- filename: ioconnex-dev-affiliate-api-openapi.yml
  format: yaml
  label: ioconnex-dev Affiliate API
  slug: ioconnex-dev-affiliate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-affiliate-api-openapi.yml
- filename: ioconnex-dev-billing-api-openapi.yml
  format: yaml
  label: ioconnex-dev Billing API
  slug: ioconnex-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-billing-api-openapi.yml
- filename: ioconnex-dev-convert-api-openapi.yml
  format: yaml
  label: ioconnex-dev Convert API
  slug: ioconnex-dev-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-convert-api-openapi.yml
- filename: ioconnex-dev-fetch-api-openapi.yml
  format: yaml
  label: ioconnex-dev Fetch API
  slug: ioconnex-dev-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-fetch-api-openapi.yml
- filename: ioconnex-dev-health-api-openapi.yml
  format: yaml
  label: ioconnex-dev Health API
  slug: ioconnex-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-health-api-openapi.yml
- filename: ioconnex-dev-paid-api-openapi.yml
  format: yaml
  label: ioconnex-dev Paid API
  slug: ioconnex-dev-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-paid-api-openapi.yml
- filename: ioconnex-dev-price-api-openapi.yml
  format: yaml
  label: ioconnex-dev Price API
  slug: ioconnex-dev-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-price-api-openapi.yml
- filename: ioconnex-dev-search-api-openapi.yml
  format: yaml
  label: ioconnex-dev Search API
  slug: ioconnex-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ioconnex-dev/openapi/ioconnex-dev-search-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'An agent acting with your credentials acts as you: you authorize, and are financially responsible for, its usage and charges.'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: By submitting a signed payment authorization (EIP-3009), you authorize the on-chain debit.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://ioconnex.dev/llms.txt
    x-probed: https://ioconnex.dev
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
name: ioconnex-dev
provenance_date: '2026-11-09'
provider_name: ioconnex-dev
provider_slug: ioconnex-dev
slug: ioconnex-dev-ai-preferences
source_date: '2026-11-09'
source_filename: ioconnex-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://search.ioconnex.dev/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ioconnex-dev\naid: ioconnex-dev\nurl: https://search.ioconnex.dev/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'An agent acting with your credentials acts as you: you authorize, and are financially responsible for,\n    its usage and charges.'\nagent_purchases:\n  stance: conditional\n  text: By submitting a signed payment authorization (EIP-3009), you authorize the on-chain debit.\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://ioconnex.dev/llms.txt\n  x-probed: https://ioconnex.dev\n"
source_yaml_url: https://artifacts.apis.io/ioconnex-dev/ai-preferences/ioconnex-dev-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from ioconnex-dev's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- MCP
- Search
- Document Conversion
- Price-Tracking
---
