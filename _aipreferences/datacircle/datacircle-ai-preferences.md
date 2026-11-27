---
api_specs:
- filename: datacircle-datacircle-api-openapi.yml
  format: yaml
  label: Datacircle Datacircle API
  slug: datacircle-datacircle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacircle/openapi/datacircle-datacircle-api-openapi.yml
- filename: datacircle-fetchin-api-openapi.yml
  format: yaml
  label: Datacircle Fetchin API
  slug: datacircle-fetchin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacircle/openapi/datacircle-fetchin-api-openapi.yml
- filename: datacircle-harvestapi-api-openapi.yml
  format: yaml
  label: Datacircle Harvest API
  slug: datacircle-harvestapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacircle/openapi/datacircle-harvestapi-api-openapi.yml
- filename: datacircle-up2data-api-openapi.yml
  format: yaml
  label: Datacircle Up2 Data API
  slug: datacircle-up2data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datacircle/openapi/datacircle-up2data-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Anyone can call our API and our MCP server, with no key.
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
    llms_txt_url: https://datacircle.dev/llms.txt
    x-probed: https://datacircle.dev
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
name: Datacircle
provenance_date: '2026-11-09'
provider_name: Datacircle
provider_slug: datacircle
slug: datacircle-ai-preferences
source_date: '2026-11-09'
source_filename: datacircle-ai-preferences.yml
source_heading: AI Preferences
source_page: https://datacircle.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Datacircle\naid: datacircle\nurl: https://datacircle.dev/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Anyone can call our API and our MCP server, with no key.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://datacircle.dev/llms.txt\n  x-probed: https://datacircle.dev\n"
source_yaml_url: https://artifacts.apis.io/datacircle/ai-preferences/datacircle-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Datacircle's own page on 2026-11-09.
synthetic: false
tags:
- Company
- B2B Data
- MCP
- API Directory
- Benchmarks
- Open Data
---
