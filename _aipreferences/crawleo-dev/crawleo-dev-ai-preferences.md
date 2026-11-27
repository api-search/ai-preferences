---
api_specs:
- filename: crawleo-dev-crawl-api-openapi.yml
  format: yaml
  label: crawleo-dev Crawl API
  slug: crawleo-dev-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawleo-dev/openapi/crawleo-dev-crawl-api-openapi.yml
- filename: crawleo-dev-google-maps-api-openapi.yml
  format: yaml
  label: crawleo-dev Google Maps API
  slug: crawleo-dev-google-maps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawleo-dev/openapi/crawleo-dev-google-maps-api-openapi.yml
- filename: crawleo-dev-search-api-openapi.yml
  format: yaml
  label: crawleo-dev Search API
  slug: crawleo-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crawleo-dev/openapi/crawleo-dev-search-api-openapi.yml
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
    content_signals: false
    llms_txt_url: https://www.crawleo.dev/llms.txt
    x-probed: https://crawleo.dev
  train_ai:
    stance: prohibited
    text: we do not use your API traffic to train AI/ML models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: crawleo-dev
provenance_date: '2026-11-09'
provider_name: crawleo-dev
provider_slug: crawleo-dev
slug: crawleo-dev-ai-preferences
source_date: '2026-11-09'
source_filename: crawleo-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.crawleo.dev/policies/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: crawleo-dev\naid: crawleo-dev\nurl: https://www.crawleo.dev/policies/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: we do not use your API traffic to train AI/ML models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.crawleo.dev/llms.txt\n  x-probed: https://crawleo.dev\n"
source_yaml_url: https://artifacts.apis.io/crawleo-dev/ai-preferences/crawleo-dev-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from crawleo-dev's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Search
- Crawling
- MCP
---
