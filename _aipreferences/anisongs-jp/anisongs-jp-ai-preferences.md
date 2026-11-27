---
api_specs:
- filename: anisongs-jp-check-purity-api-openapi.yml
  format: yaml
  label: Anisongs Check Purity API
  slug: anisongs-jp-check-purity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anisongs-jp/openapi/anisongs-jp-check-purity-api-openapi.yml
- filename: anisongs-jp-create-playlist-api-openapi.yml
  format: yaml
  label: Anisongs Create Playlist API
  slug: anisongs-jp-create-playlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anisongs-jp/openapi/anisongs-jp-create-playlist-api-openapi.yml
- filename: anisongs-jp-get-artist-api-openapi.yml
  format: yaml
  label: Anisongs Get Artist API
  slug: anisongs-jp-get-artist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anisongs-jp/openapi/anisongs-jp-get-artist-api-openapi.yml
- filename: anisongs-jp-get-program-api-openapi.yml
  format: yaml
  label: Anisongs Get Program API
  slug: anisongs-jp-get-program-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anisongs-jp/openapi/anisongs-jp-get-program-api-openapi.yml
- filename: anisongs-jp-search-tracks-api-openapi.yml
  format: yaml
  label: Anisongs Search Tracks API
  slug: anisongs-jp-search-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anisongs-jp/openapi/anisongs-jp-search-tracks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: place excessive load that disrupts the Service, or scrape data comprehensively via automated bulk access
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: You may search tracks, browse works and artists, check anime-song purity, and build playlists via the Web, the mobile app, or connectors (MCP / API) of supported AI assistants (such as Claude and ChatGPT).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://anisongs.jp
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
name: Anisongs
provenance_date: '2026-11-09'
provider_name: Anisongs
provider_slug: anisongs-jp
slug: anisongs-jp-ai-preferences
source_date: '2026-11-09'
source_filename: anisongs-jp-ai-preferences.yml
source_heading: AI Preferences
source_page: https://anisongs.jp/terms.php
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Anisongs\naid: anisongs-jp\nurl: https://anisongs.jp/terms.php\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You may search tracks, browse works and artists, check anime-song purity, and build playlists via the Web,\n    the mobile app, or connectors (MCP / API) of supported AI assistants (such as Claude and ChatGPT).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: place excessive load that disrupts the Service, or scrape data comprehensively via\
  \ automated bulk access\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://anisongs.jp\n"
source_yaml_url: https://artifacts.apis.io/anisongs-jp/ai-preferences/anisongs-jp-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Anisongs's own page on 2026-11-09.
synthetic: false
tags:
- Anime
- Music
- Database
- Japanese
- Entertainment
---
