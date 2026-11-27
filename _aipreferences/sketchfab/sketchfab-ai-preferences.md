---
api_specs:
- filename: sketchfab-download-api-openapi.yml
  format: yaml
  label: Sketchfab Download API
  slug: sketchfab-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-download-api-openapi.yml
- filename: sketchfab-bookmarks-api-openapi.yml
  format: yaml
  label: Sketchfab Bookmarks API
  slug: sketchfab-bookmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-bookmarks-api-openapi.yml
- filename: sketchfab-categories-api-openapi.yml
  format: yaml
  label: Sketchfab Categories API
  slug: sketchfab-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-categories-api-openapi.yml
- filename: sketchfab-collections-api-openapi.yml
  format: yaml
  label: Sketchfab Collections API
  slug: sketchfab-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-collections-api-openapi.yml
- filename: sketchfab-comments-api-openapi.yml
  format: yaml
  label: Sketchfab Comments API
  slug: sketchfab-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-comments-api-openapi.yml
- filename: sketchfab-likes-api-openapi.yml
  format: yaml
  label: Sketchfab Likes API
  slug: sketchfab-likes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-likes-api-openapi.yml
- filename: sketchfab-models-api-openapi.yml
  format: yaml
  label: Sketchfab Models API
  slug: sketchfab-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-models-api-openapi.yml
- filename: sketchfab-orgs-api-openapi.yml
  format: yaml
  label: Sketchfab Orgs API
  slug: sketchfab-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-orgs-api-openapi.yml
- filename: sketchfab-search-api-openapi.yml
  format: yaml
  label: Sketchfab Search API
  slug: sketchfab-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-search-api-openapi.yml
- filename: sketchfab-tags-api-openapi.yml
  format: yaml
  label: Sketchfab Tags API
  slug: sketchfab-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-tags-api-openapi.yml
- filename: sketchfab-users-api-openapi.yml
  format: yaml
  label: Sketchfab Users API
  slug: sketchfab-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-users-api-openapi.yml
- filename: sketchfab-o-embed-api-openapi.yml
  format: yaml
  label: Sketchfab o Embed API
  slug: sketchfab-o-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-o-embed-api-openapi.yml
- filename: sketchfab-oauth-api-openapi.yml
  format: yaml
  label: Sketchfab O Auth API
  slug: sketchfab-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sketchfab/openapi/sketchfab-oauth-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Except where explicitly allowed by this Agreement, collect, aggregate, mine, scrape, or otherwise use any Sketchfab Content or User Content for the purposes of publishing, selling, distributing or otherwise making the content available to others to use, download or copy;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: In addition to safety, we may further classify your content to provide services like search, recommendations and content discovery.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://sketchfab.com
  train_ai:
    stance: allowed
    text: We use User Content to improve how the Safety and Discovery Tools operate.
  train_genai:
    stance: prohibited
    text: KitBash does not use User Content and does not license User Content to third parties for use in datasets for, training of, or as inputs to Generative AI Programs.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Sketchfab
provenance_date: '2026-11-10'
provider_name: Sketchfab
provider_slug: sketchfab
slug: sketchfab-ai-preferences
source_date: '2026-11-10'
source_filename: sketchfab-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sketchfab.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sketchfab\naid: sketchfab\nurl: https://sketchfab.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: We use User Content to improve how the Safety and Discovery Tools operate.\ntrain_genai:\n  stance: prohibited\n  text: KitBash does not use User Content and does not license User Content to third parties for use in datasets\n    for, training of, or as inputs to Generative AI Programs.\nai_use:\n  stance: allowed\n  text: In addition to safety, we may further classify your content to provide services like search, recommendations\n    and content discovery.\nagent_onboarding:\n  stance:\
  \ unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Except where explicitly allowed by this Agreement, collect, aggregate, mine, scrape, or otherwise use any\n    Sketchfab Content or User Content for the purposes of publishing, selling, distributing or otherwise making\n    the content available to others to use, download or copy;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://sketchfab.com\n"
source_yaml_url: https://artifacts.apis.io/sketchfab/ai-preferences/sketchfab-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Sketchfab's own page on 2026-11-10.
synthetic: false
tags:
- 3D
- Models
- Marketplace
- Viewer
- WebGL
- glTF
- Augmented Reality
- Virtual Reality
- Creative
- Epic Games
---
