---
api_specs:
- filename: ragfeed-de-batch-api-openapi.yml
  format: yaml
  label: ragfeed-de Batch API
  slug: ragfeed-de-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-batch-api-openapi.yml
- filename: ragfeed-de-crawl-api-openapi.yml
  format: yaml
  label: ragfeed-de Crawl API
  slug: ragfeed-de-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-crawl-api-openapi.yml
- filename: ragfeed-de-extract-api-openapi.yml
  format: yaml
  label: ragfeed-de Extract API
  slug: ragfeed-de-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-extract-api-openapi.yml
- filename: ragfeed-de-map-api-openapi.yml
  format: yaml
  label: ragfeed-de Map API
  slug: ragfeed-de-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-map-api-openapi.yml
- filename: ragfeed-de-monitor-api-openapi.yml
  format: yaml
  label: ragfeed-de Monitor API
  slug: ragfeed-de-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-monitor-api-openapi.yml
- filename: ragfeed-de-parse-api-openapi.yml
  format: yaml
  label: ragfeed-de Parse API
  slug: ragfeed-de-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-parse-api-openapi.yml
- filename: ragfeed-de-scrape-api-openapi.yml
  format: yaml
  label: ragfeed-de Scrape API
  slug: ragfeed-de-scrape-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-scrape-api-openapi.yml
- filename: ragfeed-de-search-api-openapi.yml
  format: yaml
  label: ragfeed-de Search API
  slug: ragfeed-de-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-search-api-openapi.yml
- filename: ragfeed-de-team-api-openapi.yml
  format: yaml
  label: ragfeed-de Team API
  slug: ragfeed-de-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-team-api-openapi.yml
- filename: ragfeed-de-v1-legacy-api-openapi.yml
  format: yaml
  label: ragfeed-de v1 (legacy) API
  slug: ragfeed-de-v1-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ragfeed-de/openapi/ragfeed-de-v1-legacy-api-openapi.yml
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
    stance: allowed
    text: bewertet eine KI jede geänderte Seite und jeden neuen Suchtreffer als „wesentlich“ oder „nicht wesentlich“
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://ragfeed.de/llms.txt
    x-probed: https://ragfeed.de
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
name: ragfeed-de
provenance_date: '2026-11-10'
provider_name: ragfeed-de
provider_slug: ragfeed-de
slug: ragfeed-de-ai-preferences
source_date: '2026-11-10'
source_filename: ragfeed-de-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ragfeed.de/agb
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ragfeed-de\naid: ragfeed-de\nurl: https://ragfeed.de/agb\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: bewertet eine KI jede geänderte Seite und jeden neuen Suchtreffer als „wesentlich“ oder „nicht wesentlich“\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://ragfeed.de/llms.txt\n  x-probed:\
  \ https://ragfeed.de\n"
source_yaml_url: https://artifacts.apis.io/ragfeed-de/ai-preferences/ragfeed-de-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from ragfeed-de's own page on 2026-11-10.
synthetic: false
tags:
- Web Scraping
- Ai Data
- EU Hosting
- Compliance
- Software-as-a-Service
---
