---
api_specs:
- filename: listennotes-insights-api-api-openapi.yml
  format: yaml
  label: Listen Notes Insights API
  slug: insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listennotes/openapi/listennotes-insights-api-api-openapi.yml
- filename: listennotes-playlist-api-api-openapi.yml
  format: yaml
  label: Listen Notes Playlist API
  slug: playlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listennotes/openapi/listennotes-playlist-api-api-openapi.yml
- filename: listennotes-podcaster-api-api-openapi.yml
  format: yaml
  label: Listen Notes Podcaster API
  slug: listennotes-podcaster-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listennotes/openapi/listennotes-podcaster-api-api-openapi.yml
- filename: listennotes-search-api-api-openapi.yml
  format: yaml
  label: Listen Notes Search API
  slug: listennotes-search-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listennotes/openapi/listennotes-search-api-api-openapi.yml
- filename: listennotes-directory-api-api-openapi.yml
  format: yaml
  label: Listen Notes Directory API
  slug: listennotes-directory-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listennotes/openapi/listennotes-directory-api-api-openapi.yml
- filename: listennotes-listen-api-podcast-search-directory-and-insights-api-api-openapi.yml
  format: yaml
  label: 'Listen Notes Listen API: Podcast Search, Directory, And Insights API'
  slug: listennotes-listen-api-podcast-search-directory-and-insights-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/listennotes/openapi/listennotes-listen-api-podcast-search-directory-and-insights-api-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: try to access them using a method other than the interface and the instructions that we provide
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.listennotes.com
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
name: Listen Notes
provenance_date: '2026-11-09'
provider_name: Listen Notes
provider_slug: listennotes
slug: listennotes-ai-preferences
source_date: '2026-11-09'
source_filename: listennotes-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.listennotes.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Listen Notes\naid: listennotes\nurl: https://www.listennotes.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: try to access them using a method other than the interface and the instructions that we provide\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.listennotes.com\n"
source_yaml_url: https://artifacts.apis.io/listennotes/ai-preferences/listennotes-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Listen Notes's own page on 2026-11-09.
synthetic: false
tags:
- Podcasts
- Podcast Search
- Podcast Directory
- Search
- Audio
- Media
- Podcast Insights
---
