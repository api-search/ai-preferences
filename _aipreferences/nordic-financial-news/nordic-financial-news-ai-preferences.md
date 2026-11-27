---
api_specs:
- filename: nordic-financial-news-articles-api-openapi.yml
  format: yaml
  label: Nordic Financial News Articles API
  slug: nordic-financial-news-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-articles-api-openapi.yml
- filename: nordic-financial-news-calendar-events-api-openapi.yml
  format: yaml
  label: Nordic Financial News Calendar Events API
  slug: nordic-financial-news-calendar-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-calendar-events-api-openapi.yml
- filename: nordic-financial-news-categories-api-openapi.yml
  format: yaml
  label: Nordic Financial News Categories API
  slug: nordic-financial-news-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-categories-api-openapi.yml
- filename: nordic-financial-news-companies-api-openapi.yml
  format: yaml
  label: Nordic Financial News Companies API
  slug: nordic-financial-news-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-companies-api-openapi.yml
- filename: nordic-financial-news-countries-api-openapi.yml
  format: yaml
  label: Nordic Financial News Countries API
  slug: nordic-financial-news-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-countries-api-openapi.yml
- filename: nordic-financial-news-event-types-api-openapi.yml
  format: yaml
  label: Nordic Financial News Event Types API
  slug: nordic-financial-news-event-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-event-types-api-openapi.yml
- filename: nordic-financial-news-events-api-openapi.yml
  format: yaml
  label: Nordic Financial News Events API
  slug: nordic-financial-news-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-events-api-openapi.yml
- filename: nordic-financial-news-exchanges-api-openapi.yml
  format: yaml
  label: Nordic Financial News Exchanges API
  slug: nordic-financial-news-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-exchanges-api-openapi.yml
- filename: nordic-financial-news-health-api-openapi.yml
  format: yaml
  label: Nordic Financial News Health API
  slug: nordic-financial-news-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-health-api-openapi.yml
- filename: nordic-financial-news-indices-api-openapi.yml
  format: yaml
  label: Nordic Financial News Indices API
  slug: nordic-financial-news-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-indices-api-openapi.yml
- filename: nordic-financial-news-meta-api-openapi.yml
  format: yaml
  label: Nordic Financial News Meta API
  slug: nordic-financial-news-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-meta-api-openapi.yml
- filename: nordic-financial-news-search-api-openapi.yml
  format: yaml
  label: Nordic Financial News Search API
  slug: nordic-financial-news-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-search-api-openapi.yml
- filename: nordic-financial-news-sources-api-openapi.yml
  format: yaml
  label: Nordic Financial News Sources API
  slug: nordic-financial-news-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-sources-api-openapi.yml
- filename: nordic-financial-news-stories-api-openapi.yml
  format: yaml
  label: Nordic Financial News Stories API
  slug: nordic-financial-news-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-stories-api-openapi.yml
- filename: nordic-financial-news-watchlists-api-openapi.yml
  format: yaml
  label: Nordic Financial News Watchlists API
  slug: nordic-financial-news-watchlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nordic-financial-news/openapi/nordic-financial-news-watchlists-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape, crawl, or harvest content from the Service by automated means, except through the official API or MCP server in accordance with your subscription plan.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Process NFN Content with third-party tools and AI services acting on your behalf, provided they are bound by confidentiality, do not retain NFN Content beyond what the processing requires, and do not use it to train their own models.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://nordicfinancialnews.com/llms.txt
    x-probed: https://nordicfinancialnews.com
  train_ai:
    stance: conditional
    text: Use NFN Content as training or fine-tuning data for any model intended to generate, translate, summarise, or otherwise reproduce news content or NFN Content.
  train_genai:
    stance: prohibited
    text: Use NFN Content as training or fine-tuning data for any model intended to generate, translate, summarise, or otherwise reproduce news content or NFN Content.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Nordic Financial News
provenance_date: '2026-11-10'
provider_name: Nordic Financial News
provider_slug: nordic-financial-news
slug: nordic-financial-news-ai-preferences
source_date: '2026-11-10'
source_filename: nordic-financial-news-ai-preferences.yml
source_heading: AI Preferences
source_page: https://nordicfinancialnews.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nordic Financial News\naid: nordic-financial-news\nurl: https://nordicfinancialnews.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use NFN Content as training or fine-tuning data for any model intended to generate, translate, summarise,\n    or otherwise reproduce news content or NFN Content.\ntrain_genai:\n  stance: prohibited\n  text: Use NFN Content as training or fine-tuning data for any model intended to generate, translate, summarise,\n    or otherwise reproduce news content or NFN Content.\nai_use:\n  stance: allowed\n  text: Process NFN Content with third-party tools\
  \ and AI services acting on your behalf, provided they are bound\n    by confidentiality, do not retain NFN Content beyond what the processing requires, and do not use it to train\n    their own models.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scrape, crawl, or harvest content from the Service by automated means, except through the official API or\n    MCP server in accordance with your subscription plan.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://nordicfinancialnews.com/llms.txt\n  x-probed: https://nordicfinancialnews.com\n"
source_yaml_url: https://artifacts.apis.io/nordic-financial-news/ai-preferences/nordic-financial-news-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Nordic Financial News's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Financial News
- Nordic
- Market Data
- Financial Calendar
- MCP
- News API
---
