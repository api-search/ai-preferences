---
api_specs:
- filename: artlist-album-api-openapi.yml
  format: yaml
  label: Artlist Album API
  slug: artlist-album-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artlist/openapi/artlist-album-api-openapi.yml
- filename: artlist-artist-api-openapi.yml
  format: yaml
  label: Artlist Artist API
  slug: artlist-artist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artlist/openapi/artlist-artist-api-openapi.yml
- filename: artlist-downloadable-api-openapi.yml
  format: yaml
  label: Artlist Downloadable API
  slug: artlist-downloadable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artlist/openapi/artlist-downloadable-api-openapi.yml
- filename: artlist-song-api-openapi.yml
  format: yaml
  label: Artlist Song API
  slug: artlist-song-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artlist/openapi/artlist-song-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You are forbidden from accessing the Site or any Proprietary Content using any automated means or technology, such as robots, botnets, spiders, crawlers or scrapers
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Artlist may use third-party Model providers to provide the AI Services and generate Output
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://artlist.io/llms.txt
    x-probed: https://artlist.io
  train_ai:
    stance: prohibited
    text: You are forbidden from using any Proprietary Content and/or data and/or information and/or the Site for purposes of machine learning and/or Artificial Intelligence (“AI”) training.
  train_genai:
    stance: prohibited
    text: This includes using voices provided through the Voice Over tool to create, train, or generate voice models or voice clones, whether on the Artlist platform or on any other platform.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Artlist
provenance_date: '2026-11-09'
provider_name: Artlist
provider_slug: artlist
slug: artlist-ai-preferences
source_date: '2026-11-09'
source_filename: artlist-ai-preferences.yml
source_heading: AI Preferences
source_page: https://artlist.io/help-center/privacy-terms/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Artlist\naid: artlist\nurl: https://artlist.io/help-center/privacy-terms/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You are forbidden from using any Proprietary Content and/or data and/or information and/or the Site for\n    purposes of machine learning and/or Artificial Intelligence (“AI”) training.\ntrain_genai:\n  stance: prohibited\n  text: This includes using voices provided through the Voice Over tool to create, train, or generate voice models\n    or voice clones, whether on the Artlist platform or on any other platform.\nai_use:\n  stance: conditional\n  text:\
  \ Artlist may use third-party Model providers to provide the AI Services and generate Output\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You are forbidden from accessing the Site or any Proprietary Content using any automated means or technology,\n    such as robots, botnets, spiders, crawlers or scrapers\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://artlist.io/llms.txt\n  x-probed: https://artlist.io\n"
source_yaml_url: https://artifacts.apis.io/artlist/ai-preferences/artlist-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Artlist's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Music
- Audio
- Media
- Stock Media
- Content Licensing
- Creative Tools
- Search
- Generative AI
- Video
---
