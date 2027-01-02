---
api_specs:
- filename: daily-dev-bookmarks-api-openapi.yml
  format: yaml
  label: daily-dev Bookmarks API
  slug: daily-dev-bookmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-bookmarks-api-openapi.yml
- filename: daily-dev-custom-feeds-api-openapi.yml
  format: yaml
  label: daily-dev Custom Feeds API
  slug: daily-dev-custom-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-custom-feeds-api-openapi.yml
- filename: daily-dev-experiences-api-openapi.yml
  format: yaml
  label: daily-dev Experiences API
  slug: daily-dev-experiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-experiences-api-openapi.yml
- filename: daily-dev-feed-filters-api-openapi.yml
  format: yaml
  label: daily-dev Feed Filters API
  slug: daily-dev-feed-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-feed-filters-api-openapi.yml
- filename: daily-dev-feeds-api-openapi.yml
  format: yaml
  label: daily-dev Feeds API
  slug: daily-dev-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-feeds-api-openapi.yml
- filename: daily-dev-for-you-api-openapi.yml
  format: yaml
  label: daily-dev For You API
  slug: daily-dev-for-you-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-for-you-api-openapi.yml
- filename: daily-dev-notifications-api-openapi.yml
  format: yaml
  label: daily-dev Notifications API
  slug: daily-dev-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-notifications-api-openapi.yml
- filename: daily-dev-plugins-api-openapi.yml
  format: yaml
  label: daily-dev Plugins API
  slug: daily-dev-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-plugins-api-openapi.yml
- filename: daily-dev-posts-api-openapi.yml
  format: yaml
  label: daily-dev Posts API
  slug: daily-dev-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-posts-api-openapi.yml
- filename: daily-dev-profile-api-openapi.yml
  format: yaml
  label: daily-dev Profile API
  slug: daily-dev-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-profile-api-openapi.yml
- filename: daily-dev-recommend-api-openapi.yml
  format: yaml
  label: daily-dev Recommend API
  slug: daily-dev-recommend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-recommend-api-openapi.yml
- filename: daily-dev-search-api-openapi.yml
  format: yaml
  label: daily-dev Search API
  slug: daily-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-search-api-openapi.yml
- filename: daily-dev-stack-api-openapi.yml
  format: yaml
  label: daily-dev Stack API
  slug: daily-dev-stack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-stack-api-openapi.yml
- filename: daily-dev-tags-api-openapi.yml
  format: yaml
  label: daily-dev Tags API
  slug: daily-dev-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/daily-dev/openapi/daily-dev-tags-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: develop, support or use any means, including any automated device, script or bot, to scrape (such as access or copy in bulk, retrieve, harvest, or index any portion) the Application or any data of any kind available on the Application or related thereto, for any purpose
  agent_onboarding:
    stance: prohibited
    text: create an account with the Application through unauthorized means, including but not limited to, by using an automated device, script, bot, spider, crawler or scraper
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: including by scripts, automations, and AI agents acting on your behalf
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://daily.dev/llms.txt
    x-probed: https://daily.dev
  train_ai:
    stance: prohibited
    text: use any data returned by the Public API to train, fine-tune, or otherwise improve a machine-learning or other model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: daily-dev
provenance_date: '2026-11-09'
provider_name: daily-dev
provider_slug: daily-dev
slug: daily-dev-ai-preferences
source_date: '2026-11-09'
source_filename: daily-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://daily.dev/tos/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: daily-dev\naid: daily-dev\nurl: https://daily.dev/tos/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use any data returned by the Public API to train, fine-tune, or otherwise improve a machine-learning or\n    other model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: including by scripts, automations, and AI agents acting on your behalf\nagent_onboarding:\n  stance: prohibited\n  text: create an account with the Application through unauthorized means, including but not limited to, by using\n    an automated device, script, bot, spider, crawler\
  \ or scraper\nagent_actions:\n  stance: prohibited\n  text: develop, support or use any means, including any automated device, script or bot, to scrape (such as access\n    or copy in bulk, retrieve, harvest, or index any portion) the Application or any data of any kind available\n    on the Application or related thereto, for any purpose\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://daily.dev/llms.txt\n  x-probed: https://daily.dev\n"
source_yaml_url: https://artifacts.apis.io/daily-dev/ai-preferences/daily-dev-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from daily-dev's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Developer Tools
- News Aggregator
- Artificial Intelligence
- Community
---
