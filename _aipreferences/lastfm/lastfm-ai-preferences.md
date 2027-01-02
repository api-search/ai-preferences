---
api_specs:
- filename: lastfm-album-api-openapi.yml
  format: yaml
  label: Last.fm Album API
  slug: lastfm-album-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-album-api-openapi.yml
- filename: lastfm-artist-api-openapi.yml
  format: yaml
  label: Last.fm Artist API
  slug: lastfm-artist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-artist-api-openapi.yml
- filename: lastfm-auth-api-openapi.yml
  format: yaml
  label: Last.fm Auth API
  slug: lastfm-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-auth-api-openapi.yml
- filename: lastfm-chart-api-openapi.yml
  format: yaml
  label: Last.fm Chart API
  slug: lastfm-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-chart-api-openapi.yml
- filename: lastfm-geo-api-openapi.yml
  format: yaml
  label: Last.fm Geo API
  slug: lastfm-geo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-geo-api-openapi.yml
- filename: lastfm-library-api-openapi.yml
  format: yaml
  label: Last.fm Library API
  slug: lastfm-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-library-api-openapi.yml
- filename: lastfm-tag-api-openapi.yml
  format: yaml
  label: Last.fm Tag API
  slug: lastfm-tag-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-tag-api-openapi.yml
- filename: lastfm-track-api-openapi.yml
  format: yaml
  label: Last.fm Track API
  slug: lastfm-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-track-api-openapi.yml
- filename: lastfm-user-api-openapi.yml
  format: yaml
  label: Last.fm User API
  slug: lastfm-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lastfm/openapi/lastfm-user-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You must not gather any other data from Last.fm in any other way.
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
    x-probed: https://www.last.fm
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
name: Last.fm
provenance_date: '2026-11-09'
provider_name: Last.fm
provider_slug: lastfm
slug: lastfm-ai-preferences
source_date: '2026-11-09'
source_filename: lastfm-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.last.fm/api/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Last.fm\naid: lastfm\nurl: https://www.last.fm/api/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You must not gather any other data from Last.fm in any other way.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.last.fm\n"
source_yaml_url: https://artifacts.apis.io/lastfm/ai-preferences/lastfm-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Last.fm's own page on 2026-11-09.
synthetic: false
tags:
- Music
- Audio
- Scrobbling
- Recommendations
- Charts
- Public APIs
- Audio Scrobbler
---
