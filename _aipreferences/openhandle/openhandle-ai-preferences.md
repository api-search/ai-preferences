---
api_specs:
- filename: openhandle-instagram-api-openapi.yml
  format: yaml
  label: Openhandle Instagram API
  slug: openhandle-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhandle/openapi/openhandle-instagram-api-openapi.yml
- filename: openhandle-reddit-api-openapi.yml
  format: yaml
  label: Openhandle Reddit API
  slug: openhandle-reddit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhandle/openapi/openhandle-reddit-api-openapi.yml
- filename: openhandle-test-data-api-openapi.yml
  format: yaml
  label: Openhandle Test Data API
  slug: openhandle-test-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhandle/openapi/openhandle-test-data-api-openapi.yml
- filename: openhandle-tiktok-api-openapi.yml
  format: yaml
  label: Openhandle Tiktok API
  slug: openhandle-tiktok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhandle/openapi/openhandle-tiktok-api-openapi.yml
- filename: openhandle-twitter-api-openapi.yml
  format: yaml
  label: Openhandle Twitter API
  slug: openhandle-twitter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhandle/openapi/openhandle-twitter-api-openapi.yml
- filename: openhandle-utilities-api-openapi.yml
  format: yaml
  label: Openhandle Utilities API
  slug: openhandle-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openhandle/openapi/openhandle-utilities-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: The Service only reads. It never likes, follows, posts, comments, or messages on any account, on your behalf or anyone else's.
  agent_onboarding:
    stance: allowed
    text: When you approve a client, we create an API key named after that client.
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
    llms_txt_url: https://openhandle.dev/llms.txt
    x-probed: https://openhandle.dev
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
name: Openhandle
provenance_date: '2026-11-10'
provider_name: Openhandle
provider_slug: openhandle
slug: openhandle-ai-preferences
source_date: '2026-11-10'
source_filename: openhandle-ai-preferences.yml
source_heading: AI Preferences
source_page: https://openhandle.dev/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Openhandle\naid: openhandle\nurl: https://openhandle.dev/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: When you approve a client, we create an API key named after that client.\nagent_actions:\n  stance: conditional\n  text: The Service only reads. It never likes, follows, posts, comments, or messages on any account, on your behalf\n    or anyone else's.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://openhandle.dev/llms.txt\n  x-probed: https://openhandle.dev\n"
source_yaml_url: https://artifacts.apis.io/openhandle/ai-preferences/openhandle-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Openhandle's own page on 2026-11-10.
synthetic: false
tags:
- Social Data
- Instagram
- TikTok
- Twitter
- Reddit
- Public Data
- social-media-api
- MCP
- creator-analytics
- Social Listening
---
