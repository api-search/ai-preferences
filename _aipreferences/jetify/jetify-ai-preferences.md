---
api_specs:
- filename: jetify-pkg-api-openapi.yml
  format: yaml
  label: Jetify Pkg API
  slug: jetify-pkg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetify/openapi/jetify-pkg-api-openapi.yml
- filename: jetify-resolve-api-openapi.yml
  format: yaml
  label: Jetify Resolve API
  slug: jetify-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetify/openapi/jetify-resolve-api-openapi.yml
- filename: jetify-search-api-openapi.yml
  format: yaml
  label: Jetify Search API
  slug: jetify-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetify/openapi/jetify-search-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you shall not use any manual or automated software, devices or other processes (including but not limited to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to "scrape" or download data from any web pages contained in the Services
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
    x-probed: https://www.jetify.com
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
name: Jetify
provenance_date: '2026-11-09'
provider_name: Jetify
provider_slug: jetify
slug: jetify-ai-preferences
source_date: '2026-11-09'
source_filename: jetify-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.jetify.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Jetify\naid: jetify\nurl: https://www.jetify.com/legal/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you shall not use any manual or automated software, devices or other processes (including but not limited\n    to spiders, robots, scrapers, crawlers, avatars, data mining tools or the like) to \"scrape\" or download data\n    from any web pages contained in the Services\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.jetify.com\n"
source_yaml_url: https://artifacts.apis.io/jetify/ai-preferences/jetify-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Jetify's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Enterprise
- Developer Tools
- Nix
- Package Management
- Developer Environments
- Reproducible Builds
- CLI
- Search
---
