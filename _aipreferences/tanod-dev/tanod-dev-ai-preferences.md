---
api_specs:
- filename: tanod-dev-agentscan-api-openapi.yml
  format: yaml
  label: tanod-dev Agentscan API
  slug: tanod-dev-agentscan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-agentscan-api-openapi.yml
- filename: tanod-dev-chainpeek-api-openapi.yml
  format: yaml
  label: tanod-dev Chainpeek API
  slug: tanod-dev-chainpeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-chainpeek-api-openapi.yml
- filename: tanod-dev-dnspeek-api-openapi.yml
  format: yaml
  label: tanod-dev Dnspeek API
  slug: tanod-dev-dnspeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-dnspeek-api-openapi.yml
- filename: tanod-dev-findpeek-api-openapi.yml
  format: yaml
  label: tanod-dev Findpeek API
  slug: tanod-dev-findpeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-findpeek-api-openapi.yml
- filename: tanod-dev-imagepeek-api-openapi.yml
  format: yaml
  label: tanod-dev Imagepeek API
  slug: tanod-dev-imagepeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-imagepeek-api-openapi.yml
- filename: tanod-dev-mlpeek-api-openapi.yml
  format: yaml
  label: tanod-dev Mlpeek API
  slug: tanod-dev-mlpeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-mlpeek-api-openapi.yml
- filename: tanod-dev-pactlint-api-openapi.yml
  format: yaml
  label: tanod-dev Pactlint API
  slug: tanod-dev-pactlint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-pactlint-api-openapi.yml
- filename: tanod-dev-pdfpeek-api-openapi.yml
  format: yaml
  label: tanod-dev Pdfpeek API
  slug: tanod-dev-pdfpeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-pdfpeek-api-openapi.yml
- filename: tanod-dev-sitepeek-api-openapi.yml
  format: yaml
  label: tanod-dev Sitepeek API
  slug: tanod-dev-sitepeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-sitepeek-api-openapi.yml
- filename: tanod-dev-skypeek-api-openapi.yml
  format: yaml
  label: tanod-dev Skypeek API
  slug: tanod-dev-skypeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-skypeek-api-openapi.yml
- filename: tanod-dev-toolsniff-api-openapi.yml
  format: yaml
  label: tanod-dev Toolsniff API
  slug: tanod-dev-toolsniff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-toolsniff-api-openapi.yml
- filename: tanod-dev-txpeek-api-openapi.yml
  format: yaml
  label: tanod-dev Txpeek API
  slug: tanod-dev-txpeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-txpeek-api-openapi.yml
- filename: tanod-dev-utilpeek-api-openapi.yml
  format: yaml
  label: tanod-dev Utilpeek API
  slug: tanod-dev-utilpeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-utilpeek-api-openapi.yml
- filename: tanod-dev-weatherpeek-api-openapi.yml
  format: yaml
  label: tanod-dev Weatherpeek API
  slug: tanod-dev-weatherpeek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tanod-dev/openapi/tanod-dev-weatherpeek-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: We may block traffic that breaks these rules or harms the service.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: Paid API and MCP calls are priced per call in USDC, paid with x402 or MPP.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://tanod.dev/llms.txt
    x-probed: https://tanod.dev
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
name: tanod-dev
provenance_date: '2026-11-10'
provider_name: tanod-dev
provider_slug: tanod-dev
slug: tanod-dev-ai-preferences
source_date: '2026-11-10'
source_filename: tanod-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tanod.dev/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: tanod-dev\naid: tanod-dev\nurl: https://tanod.dev/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: We may block traffic that breaks these rules or harms the service.\nagent_purchases:\n  stance: allowed\n  text: Paid API and MCP calls are priced per call in USDC, paid with x402 or MPP.\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://tanod.dev/llms.txt\n\
  \  x-probed: https://tanod.dev\n"
source_yaml_url: https://artifacts.apis.io/tanod-dev/ai-preferences/tanod-dev-ai-preferences.yml
stated_fields:
- agent_actions
- agent_purchases
summary_line: 2 quoted statements, read from tanod-dev's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- MCP
- Tools
- Finance
- Monitoring
---
