---
api_specs:
- filename: rss-app-bundles-api-openapi.yml
  format: yaml
  label: RSS.app Bundles API
  slug: rss-app-bundles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rss-app/openapi/rss-app-bundles-api-openapi.yml
- filename: rss-app-feed-api-openapi.yml
  format: yaml
  label: RSS.app Feed API
  slug: rss-app-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rss-app/openapi/rss-app-feed-api-openapi.yml
- filename: rss-app-rss-app-api-api-openapi.yml
  format: yaml
  label: RSS.app RSS.app API
  slug: rss-app-rss-app-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rss-app/openapi/rss-app-rss-app-api-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise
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
    llms_txt_url: https://rss.app/llms.txt
    x-probed: https://rss.app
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
name: RSS.app
provenance_date: '2026-11-10'
provider_name: RSS.app
provider_slug: rss-app
slug: rss-app-ai-preferences
source_date: '2026-11-10'
source_filename: rss-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://rss.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: RSS.app\naid: rss-app\nurl: https://rss.app/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you will not access the Site through automated or non-human means, whether through a bot, script or otherwise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://rss.app/llms.txt\n  x-probed: https://rss.app\n"
source_yaml_url: https://artifacts.apis.io/rss-app/ai-preferences/rss-app-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from RSS.app's own page on 2026-11-10.
synthetic: false
tags:
- Company
- RSS
- No-Code
- Automation
- Content
---
