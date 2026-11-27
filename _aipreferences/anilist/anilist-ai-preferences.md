---
api_specs:
- filename: anilist-oauth2-api-openapi.yml
  format: yaml
  label: AniList O Auth2 API
  slug: anilist-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anilist/openapi/anilist-oauth2-api-openapi.yml
- filename: anilist-graph-ql-api-openapi.yml
  format: yaml
  label: AniList Graph QL API
  slug: anilist-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anilist/openapi/anilist-graph-ql-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Hoarding or mass collection of data from the AniList API is strictly prohibited.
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
    llms_txt_url: null
    x-probed: https://anilist.co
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
name: AniList
provenance_date: '2026-11-09'
provider_name: AniList
provider_slug: anilist
slug: anilist-ai-preferences
source_date: '2026-11-09'
source_filename: anilist-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.anilist.co/guide/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AniList\naid: anilist\nurl: https://docs.anilist.co/guide/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Hoarding or mass collection of data from the AniList API is strictly prohibited.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://anilist.co\n"
source_yaml_url: https://artifacts.apis.io/anilist/ai-preferences/anilist-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AniList's own page on 2026-11-09.
synthetic: false
tags:
- Anime
- Manga
- Entertainment
- Media
- Social
- Database
- GraphQL
- OAuth
- Public APIs
- Authentication
---
