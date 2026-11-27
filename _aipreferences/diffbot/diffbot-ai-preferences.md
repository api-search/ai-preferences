---
api_specs:
- filename: diffbot-extract-openapi.json
  format: json
  label: Diffbot Extract API
  slug: diffbot-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/_original/diffbot-extract-openapi.json
- filename: diffbot-crawl-openapi.json
  format: json
  label: Diffbot Crawl API
  slug: diffbot-crawl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/_original/diffbot-crawl-openapi.json
- filename: diffbot-natural-language-openapi.json
  format: json
  label: Diffbot Natural Language API
  slug: diffbot-natural-language-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/_original/diffbot-natural-language-openapi.json
- filename: diffbot-knowledge-graph-api-openapi.yml
  format: yaml
  label: Diffbot Knowledge Graph API
  slug: diffbot-knowledge-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-knowledge-graph-api-openapi.yml
- filename: diffbot-account-api-openapi.yml
  format: yaml
  label: Diffbot Account API
  slug: diffbot-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-account-api-openapi.yml
- filename: diffbot-analyze-api-openapi.yml
  format: yaml
  label: Diffbot Analyze API
  slug: diffbot-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-analyze-api-openapi.yml
- filename: diffbot-article-api-openapi.yml
  format: yaml
  label: Diffbot Article API
  slug: diffbot-article-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-article-api-openapi.yml
- filename: diffbot-bulk-api-openapi.yml
  format: yaml
  label: Diffbot Bulk API
  slug: diffbot-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-bulk-api-openapi.yml
- filename: diffbot-bulk-enhance-api-openapi.yml
  format: yaml
  label: Diffbot Bulk Enhance API
  slug: diffbot-bulk-enhance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-bulk-enhance-api-openapi.yml
- filename: diffbot-combine-api-openapi.yml
  format: yaml
  label: Diffbot Combine API
  slug: diffbot-combine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-combine-api-openapi.yml
- filename: diffbot-custom-api-openapi.yml
  format: yaml
  label: Diffbot Custom API
  slug: diffbot-custom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-custom-api-openapi.yml
- filename: diffbot-discussion-api-openapi.yml
  format: yaml
  label: Diffbot Discussion API
  slug: diffbot-discussion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-discussion-api-openapi.yml
- filename: diffbot-dql-search-api-openapi.yml
  format: yaml
  label: Diffbot DQL Search API
  slug: diffbot-dql-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-dql-search-api-openapi.yml
- filename: diffbot-enhance-api-openapi.yml
  format: yaml
  label: Diffbot Enhance API
  slug: diffbot-enhance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-enhance-api-openapi.yml
- filename: diffbot-event-api-openapi.yml
  format: yaml
  label: Diffbot Event API
  slug: diffbot-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-event-api-openapi.yml
- filename: diffbot-image-api-openapi.yml
  format: yaml
  label: Diffbot Image API
  slug: diffbot-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-image-api-openapi.yml
- filename: diffbot-job-api-openapi.yml
  format: yaml
  label: Diffbot Job API
  slug: diffbot-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-job-api-openapi.yml
- filename: diffbot-list-api-openapi.yml
  format: yaml
  label: Diffbot List API
  slug: diffbot-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-list-api-openapi.yml
- filename: diffbot-product-api-openapi.yml
  format: yaml
  label: Diffbot Product API
  slug: diffbot-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-product-api-openapi.yml
- filename: diffbot-video-api-openapi.yml
  format: yaml
  label: Diffbot Video API
  slug: diffbot-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-video-api-openapi.yml
- filename: diffbot-web-search-api-openapi.yml
  format: yaml
  label: Diffbot Web Search API
  slug: diffbot-web-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diffbot/openapi/diffbot-web-search-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any software, technology, or device to scrape, spider, or crawl the Site or Service or harvest or manipulate data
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
    llms_txt_url: https://www.diffbot.com/llms.txt
    x-probed: https://www.diffbot.com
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
name: Diffbot
provenance_date: '2026-11-09'
provider_name: Diffbot
provider_slug: diffbot
slug: diffbot-ai-preferences
source_date: '2026-11-09'
source_filename: diffbot-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.diffbot.com/company/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Diffbot\naid: diffbot\nurl: https://www.diffbot.com/company/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any software, technology, or device to scrape, spider, or crawl the Site or Service or harvest or manipulate\n    data\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.diffbot.com/llms.txt\n\
  \  x-probed: https://www.diffbot.com\n"
source_yaml_url: https://artifacts.apis.io/diffbot/ai-preferences/diffbot-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Diffbot's own page on 2026-11-09.
synthetic: false
tags:
- Extraction
- Harvesting
- Web Scraping
- Web
- Knowledge Graph
- Crawling
- Web Search
- Natural-Language
- Entity Resolution
- Artificial Intelligence
- Data Extraction
---
