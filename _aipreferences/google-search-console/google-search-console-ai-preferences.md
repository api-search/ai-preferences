---
api_specs:
- filename: google-search-console-sitemaps-api-openapi.yml
  format: yaml
  label: Google Search Console Sitemaps API
  slug: google-search-console-sitemaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-search-console/openapi/google-search-console-sitemaps-api-openapi.yml
- filename: google-search-console-sites-api-openapi.yml
  format: yaml
  label: Google Search Console Sites API
  slug: google-search-console-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-search-console/openapi/google-search-console-sites-api-openapi.yml
- filename: google-search-console-searchanalytics-api-openapi.yml
  format: yaml
  label: Google Search Console Search Console Searchanalytics API
  slug: google-search-console-searchanalytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-search-console/openapi/google-search-console-searchanalytics-api-openapi.yml
- filename: google-search-console-urlinspection-api-openapi.yml
  format: yaml
  label: Google Search Console URL Inspection API
  slug: google-search-console-urlinspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-search-console/openapi/google-search-console-urlinspection-api-openapi.yml
- filename: google-search-console-urltestingtools-api-openapi.yml
  format: yaml
  label: Google Search Console URL Testing Tools API
  slug: google-search-console-urltestingtools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-search-console/openapi/google-search-console-urltestingtools-api-openapi.yml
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
name: Google Search Console
provenance_date: '2026-11-09'
provider_name: Google Search Console
provider_slug: google-search-console
slug: google-search-console-ai-preferences
source_date: '2026-11-09'
source_filename: google-search-console-ai-preferences.yml
source_heading: AI Preferences
source_page: https://policies.google.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Google Search Console\naid: google-search-console\nurl: https://policies.google.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: using AI-generated content from our services to develop machine learning models or related AI technology\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: using automated means to access content from any of our services in violation of the machine-readable instructions\n    on our web pages (for example, robots.txt\
  \ files that disallow crawling, training, or other activities)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.google.com\n"
source_yaml_url: https://artifacts.apis.io/google-search-console/ai-preferences/google-search-console-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Google Search Console's own page on 2026-11-09.
synthetic: false
tags:
- Analytics
- Google
- Indexing
- Search
- Search Analytics
- SEO
- Sitemap
- URL Inspection
- Webmaster Tools
---
