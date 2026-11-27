---
api_specs:
- filename: vice-media-oembed-1-0-api-openapi.yml
  format: yaml
  label: Vice Media Oembed/1.0 API
  slug: vice-media-oembed-1-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vice-media/openapi/vice-media-oembed-1-0-api-openapi.yml
- filename: vice-media-root-api-openapi.yml
  format: yaml
  label: Vice Media Root API
  slug: vice-media-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vice-media/openapi/vice-media-root-api-openapi.yml
- filename: vice-media-wp-abilities-v1-api-openapi.yml
  format: yaml
  label: Vice Media Wp Abilities/v1 API
  slug: vice-media-wp-abilities-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vice-media/openapi/vice-media-wp-abilities-v1-api-openapi.yml
- filename: vice-media-wp-v2-api-openapi.yml
  format: yaml
  label: Vice Media Wp/v2 API
  slug: vice-media-wp-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vice-media/openapi/vice-media-wp-v2-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You also agree that you will not, including by use any robot, scraper, or other data mining technology or process, frame, mask, extract data from, copy or distribute the Materials (except as may be a result of standard search engine or Internet browser usage or as expressly authorized by Vice).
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
    x-probed: https://www.vice.com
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
name: Vice Media
provenance_date: '2026-11-10'
provider_name: Vice Media
provider_slug: vice-media
slug: vice-media-ai-preferences
source_date: '2026-11-10'
source_filename: vice-media-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.vice.com/en/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vice Media\naid: vice-media\nurl: https://www.vice.com/en/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You also agree that you will not, including by use any robot, scraper, or other data mining technology or\n    process, frame, mask, extract data from, copy or distribute the Materials (except as may be a result of standard\n    search engine or Internet browser usage or as expressly\
  \ authorized by Vice).\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.vice.com\n"
source_yaml_url: https://artifacts.apis.io/vice-media/ai-preferences/vice-media-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Vice Media's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Media
- Publishing
- News
- Digital Media
- Content
- Video
- Entertainment
- WordPress
- Syndication
- oEmbed
- Brooklyn
---
