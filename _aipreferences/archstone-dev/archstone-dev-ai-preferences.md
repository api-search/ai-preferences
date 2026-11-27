---
api_specs:
- filename: archstone-dev-capabilities-api-openapi.yml
  format: yaml
  label: Archstone Capabilities API
  slug: archstone-dev-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archstone-dev/openapi/archstone-dev-capabilities-api-openapi.yml
- filename: archstone-dev-listings-api-openapi.yml
  format: yaml
  label: Archstone Listings API
  slug: archstone-dev-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archstone-dev/openapi/archstone-dev-listings-api-openapi.yml
- filename: archstone-dev-pricing-api-openapi.yml
  format: yaml
  label: Archstone Pricing API
  slug: archstone-dev-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archstone-dev/openapi/archstone-dev-pricing-api-openapi.yml
- filename: archstone-dev-verify-openapi-api-openapi.yml
  format: yaml
  label: Archstone Verify Openapi API
  slug: archstone-dev-verify-openapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/archstone-dev/openapi/archstone-dev-verify-openapi-api-openapi.yml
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
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://archstone.dev/llms.txt
    x-probed: https://archstone.dev
  train_ai:
    stance: prohibited
    text: No analysis for our own purposes, no profiling, no training of anything
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Archstone
provenance_date: '2026-11-09'
provider_name: Archstone
provider_slug: archstone-dev
slug: archstone-dev-ai-preferences
source_date: '2026-11-09'
source_filename: archstone-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://console.archstone.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Archstone\naid: archstone-dev\nurl: https://console.archstone.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: No analysis for our own purposes, no profiling, no training of anything\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://archstone.dev/llms.txt\n  x-probed: https://archstone.dev\n"
source_yaml_url: https://artifacts.apis.io/archstone-dev/ai-preferences/archstone-dev-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Archstone's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Connector
- No-Code
- Pricing
- Business
---
