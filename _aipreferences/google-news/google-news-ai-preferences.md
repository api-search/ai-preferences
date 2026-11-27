---
api_specs:
- filename: google-news-headlines-api-openapi.yml
  format: yaml
  label: Google News RSS Headlines API
  slug: google-news-headlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-news/openapi/google-news-headlines-api-openapi.yml
- filename: google-news-search-api-openapi.yml
  format: yaml
  label: Google News RSS Search API
  slug: google-news-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-news/openapi/google-news-search-api-openapi.yml
- filename: google-news-topics-api-openapi.yml
  format: yaml
  label: Google News RSS Topics API
  slug: google-news-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-news/openapi/google-news-topics-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: using automated means to access content from any of our services in violation of the machine-readable instructions on our web pages (for example, robots.txt files that disallow crawling, training, or other activities)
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
    x-probed: https://www.google.com
  train_ai:
    stance: prohibited
    text: using AI-generated content from our services to develop machine learning models or related AI technology
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Google News RSS
provenance_date: '2026-11-09'
provider_name: Google News RSS
provider_slug: google-news
slug: google-news-ai-preferences
source_date: '2026-11-09'
source_filename: google-news-ai-preferences.yml
source_heading: AI Preferences
source_page: https://policies.google.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Google News RSS\naid: google-news\nurl: https://policies.google.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: using AI-generated content from our services to develop machine learning models or related AI technology\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: using automated means to access content from any of our services in violation of the machine-readable instructions\n    on our web pages (for example, robots.txt files that\
  \ disallow crawling, training, or other activities)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.google.com\n"
source_yaml_url: https://artifacts.apis.io/google-news/ai-preferences/google-news-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Google News RSS's own page on 2026-11-09.
synthetic: false
tags:
- Aggregation
- Google News
- Headlines
- Media
- News
- RSS
---
