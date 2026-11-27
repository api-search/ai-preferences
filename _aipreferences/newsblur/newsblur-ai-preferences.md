---
api_specs:
- filename: newsblur-authentication-api-openapi.yml
  format: yaml
  label: NewsBlur Authentication API
  slug: newsblur-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsblur/openapi/newsblur-authentication-api-openapi.yml
- filename: newsblur-classifiers-api-openapi.yml
  format: yaml
  label: NewsBlur Classifiers API
  slug: newsblur-classifiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsblur/openapi/newsblur-classifiers-api-openapi.yml
- filename: newsblur-feed-management-api-openapi.yml
  format: yaml
  label: NewsBlur Feed Management API
  slug: newsblur-feed-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsblur/openapi/newsblur-feed-management-api-openapi.yml
- filename: newsblur-feeds-api-openapi.yml
  format: yaml
  label: NewsBlur Feeds API
  slug: newsblur-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsblur/openapi/newsblur-feeds-api-openapi.yml
- filename: newsblur-import-export-api-openapi.yml
  format: yaml
  label: NewsBlur Import Export API
  slug: newsblur-import-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsblur/openapi/newsblur-import-export-api-openapi.yml
- filename: newsblur-social-api-openapi.yml
  format: yaml
  label: NewsBlur Social API
  slug: newsblur-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsblur/openapi/newsblur-social-api-openapi.yml
- filename: newsblur-stories-api-openapi.yml
  format: yaml
  label: NewsBlur Stories API
  slug: newsblur-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsblur/openapi/newsblur-stories-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (i) to spam, phish, pharm, pretext, spider, crawl, or scrape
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
    x-probed: https://www.newsblur.com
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
name: NewsBlur
provenance_date: '2026-11-10'
provider_name: NewsBlur
provider_slug: newsblur
slug: newsblur-ai-preferences
source_date: '2026-11-10'
source_filename: newsblur-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.newsblur.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: NewsBlur\naid: newsblur\nurl: https://www.newsblur.com/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (i) to spam, phish, pharm, pretext, spider, crawl, or scrape\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.newsblur.com\n"
source_yaml_url: https://artifacts.apis.io/newsblur/ai-preferences/newsblur-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from NewsBlur's own page on 2026-11-10.
synthetic: false
tags:
- Company
- RSS
- News
- Feed Reader
- Aggregator
- Social
- Content
- Media
- Open Source
- MCP
---
