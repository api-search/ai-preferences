---
api_specs:
- filename: aviation-edge-reference-api-openapi.yml
  format: yaml
  label: Aviation Edge Reference API
  slug: aviation-edge-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviation-edge/openapi/aviation-edge-reference-api-openapi.yml
- filename: aviation-edge-satellites-api-openapi.yml
  format: yaml
  label: Aviation Edge Satellites API
  slug: aviation-edge-satellites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviation-edge/openapi/aviation-edge-satellites-api-openapi.yml
- filename: aviation-edge-schedules-api-openapi.yml
  format: yaml
  label: Aviation Edge Schedules API
  slug: aviation-edge-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviation-edge/openapi/aviation-edge-schedules-api-openapi.yml
- filename: aviation-edge-notams-api-openapi.yml
  format: yaml
  label: Aviation Edge NOTA Ms API
  slug: aviation-edge-notams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviation-edge/openapi/aviation-edge-notams-api-openapi.yml
- filename: aviation-edge-realtime-api-openapi.yml
  format: yaml
  label: Aviation Edge Realtime API
  slug: aviation-edge-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviation-edge/openapi/aviation-edge-realtime-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, crawl, or build derivative databases using our data;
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
    llms_txt_url: null
    x-probed: https://aviation-edge.com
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
name: Aviation Edge
provenance_date: '2026-11-09'
provider_name: Aviation Edge
provider_slug: aviation-edge
slug: aviation-edge-ai-preferences
source_date: '2026-11-09'
source_filename: aviation-edge-ai-preferences.yml
source_heading: AI Preferences
source_page: https://aviation-edge.com/api-terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Aviation Edge\naid: aviation-edge\nurl: https://aviation-edge.com/api-terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, crawl, or build derivative databases using our data;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://aviation-edge.com\n"
source_yaml_url: https://artifacts.apis.io/aviation-edge/ai-preferences/aviation-edge-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Aviation Edge's own page on 2026-11-09.
synthetic: false
tags:
- Airlines
- Airports
- Aviation
- Flight Data
- Real-Time
---
