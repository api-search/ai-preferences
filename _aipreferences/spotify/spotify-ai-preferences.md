---
api_specs:
- filename: spotify-albums-api-openapi.yml
  format: yaml
  label: Spotify Albums API
  slug: spotify-albums-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-albums-api-openapi.yml
- filename: spotify-artists-api-openapi.yml
  format: yaml
  label: Spotify Artists API
  slug: spotify-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-artists-api-openapi.yml
- filename: spotify-audiobooks-api-openapi.yml
  format: yaml
  label: Spotify Audiobooks API
  slug: spotify-audiobooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-audiobooks-api-openapi.yml
- filename: spotify-categories-api-openapi.yml
  format: yaml
  label: Spotify Categories API
  slug: spotify-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-categories-api-openapi.yml
- filename: spotify-chapters-api-openapi.yml
  format: yaml
  label: Spotify Chapters API
  slug: spotify-chapters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-chapters-api-openapi.yml
- filename: spotify-episodes-api-openapi.yml
  format: yaml
  label: Spotify Episodes API
  slug: spotify-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-episodes-api-openapi.yml
- filename: spotify-genres-api-openapi.yml
  format: yaml
  label: Spotify Genres API
  slug: spotify-genres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-genres-api-openapi.yml
- filename: spotify-library-api-openapi.yml
  format: yaml
  label: Spotify Library API
  slug: spotify-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-library-api-openapi.yml
- filename: spotify-markets-api-openapi.yml
  format: yaml
  label: Spotify Markets API
  slug: spotify-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-markets-api-openapi.yml
- filename: spotify-player-api-openapi.yml
  format: yaml
  label: Spotify Player API
  slug: spotify-player-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-player-api-openapi.yml
- filename: spotify-playlists-api-openapi.yml
  format: yaml
  label: Spotify Playlists API
  slug: spotify-playlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-playlists-api-openapi.yml
- filename: spotify-search-api-openapi.yml
  format: yaml
  label: Spotify Search API
  slug: spotify-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-search-api-openapi.yml
- filename: spotify-shows-api-openapi.yml
  format: yaml
  label: Spotify Shows API
  slug: spotify-shows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-shows-api-openapi.yml
- filename: spotify-tracks-api-openapi.yml
  format: yaml
  label: Spotify Tracks API
  slug: spotify-tracks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-tracks-api-openapi.yml
- filename: spotify-users-api-openapi.yml
  format: yaml
  label: Spotify Users API
  slug: spotify-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spotify/openapi/spotify-users-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not improperly access, alter or store the Spotify Service or Spotify Content, including using any robot, spider, site search/retrieval application, or other tool to retrieve, duplicate, or index any portion of the Spotify Service or Spotify Content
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
    x-probed: https://www.spotify.com
  train_ai:
    stance: prohibited
    text: Do not misuse the Spotify Platform, including by using the Spotify Platform or any Spotify Content to train a machine learning or AI model
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Spotify
provenance_date: '2026-11-10'
provider_name: Spotify
provider_slug: spotify
slug: spotify-ai-preferences
source_date: '2026-11-10'
source_filename: spotify-ai-preferences.yml
source_heading: AI Preferences
source_page: https://developer.spotify.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Spotify\naid: spotify\nurl: https://developer.spotify.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Do not misuse the Spotify Platform, including by using the Spotify Platform or any Spotify Content to train\n    a machine learning or AI model\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not improperly access, alter or store the Spotify Service or Spotify Content, including using any robot,\n    spider, site\
  \ search/retrieval application, or other tool to retrieve, duplicate, or index any portion of the\n    Spotify Service or Spotify Content\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.spotify.com\n"
source_yaml_url: https://artifacts.apis.io/spotify/ai-preferences/spotify-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Spotify's own page on 2026-11-10.
synthetic: false
tags:
- Music
- Audio
- Streaming
- Podcasts
- Playlists
- Spotify
---
