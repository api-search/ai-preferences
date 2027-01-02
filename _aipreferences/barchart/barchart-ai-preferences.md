---
api_specs:
- filename: barchart-charts-and-analytics-api-openapi.yml
  format: yaml
  label: Barchart Charts and Analytics API
  slug: barchart-charts-and-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barchart/openapi/barchart-charts-and-analytics-api-openapi.yml
- filename: barchart-leaderboards-and-lists-api-openapi.yml
  format: yaml
  label: Barchart Leaderboards and Lists API
  slug: barchart-leaderboards-and-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barchart/openapi/barchart-leaderboards-and-lists-api-openapi.yml
- filename: barchart-metadata-api-openapi.yml
  format: yaml
  label: Barchart Metadata API
  slug: barchart-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barchart/openapi/barchart-metadata-api-openapi.yml
- filename: barchart-news-and-filings-api-openapi.yml
  format: yaml
  label: Barchart News and Filings API
  slug: barchart-news-and-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barchart/openapi/barchart-news-and-filings-api-openapi.yml
- filename: barchart-other-data-api-openapi.yml
  format: yaml
  label: Barchart Other Data API
  slug: barchart-other-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barchart/openapi/barchart-other-data-api-openapi.yml
- filename: barchart-price-data-api-openapi.yml
  format: yaml
  label: Barchart Price Data API
  slug: barchart-price-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barchart/openapi/barchart-price-data-api-openapi.yml
- filename: barchart-profiles-and-financial-data-api-openapi.yml
  format: yaml
  label: Barchart Profiles and Financial Data API
  slug: barchart-profiles-and-financial-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barchart/openapi/barchart-profiles-and-financial-data-api-openapi.yml
- filename: barchart-splits-dividends-and-earnings-api-openapi.yml
  format: yaml
  label: Barchart Splits, Dividends, and Earnings API
  slug: barchart-splits-dividends-and-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barchart/openapi/barchart-splits-dividends-and-earnings-api-openapi.yml
- filename: barchart-etfs-api-openapi.yml
  format: yaml
  label: Barchart ET Fs API
  slug: barchart-etfs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barchart/openapi/barchart-etfs-api-openapi.yml
- filename: barchart-cryptocurrency-data-api-openapi.yml
  format: yaml
  label: Barchart Cryptocurrency Data API
  slug: barchart-cryptocurrency-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barchart/openapi/barchart-cryptocurrency-data-api-openapi.yml
- filename: barchart-cmdtymatch-api-openapi.yml
  format: yaml
  label: Barchart cmdtyMatch API
  slug: barchart-cmdtymatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/barchart/openapi/barchart-cmdtymatch-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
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
    x-probed: https://www.barchart.com
  train_ai:
    stance: conditional
    text: 'By using the AI Features, you grant Barchart a worldwide, non-exclusive, royalty-free, perpetual, and sublicensable license to host, store, use, reproduce, and process Inputs to: (a) provide the Barchart Services and AI Features, (b) troubleshoot the performance of the Barchart Services and AI Features, (c) train, refine, improve, develop, customize, and optimize the AI Features'
  train_genai:
    stance: conditional
    text: Barchart reserves the right to modify, update, retrain, or replace the Large Language Models (LLMs) and any other AI systems.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Barchart
provenance_date: '2026-11-09'
provider_name: Barchart
provider_slug: barchart
slug: barchart-ai-preferences
source_date: '2026-11-09'
source_filename: barchart-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.barchart.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Barchart\naid: barchart\nurl: https://www.barchart.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: 'By using the AI Features, you grant Barchart a worldwide, non-exclusive, royalty-free, perpetual, and sublicensable\n    license to host, store, use, reproduce, and process Inputs to: (a) provide the Barchart Services and AI Features,\n    (b) troubleshoot the performance of the Barchart Services and AI Features, (c) train, refine, improve, develop,\n    customize, and optimize the AI Features'\ntrain_genai:\n  stance: conditional\n  text: Barchart reserves\
  \ the right to modify, update, retrain, or replace the Large Language Models (LLMs) and\n    any other AI systems.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.barchart.com\n"
source_yaml_url: https://artifacts.apis.io/barchart/ai-preferences/barchart-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Barchart's own page on 2026-11-09.
synthetic: false
tags:
- Market Data
- Financial Data
- Commodities
- Futures
- Options
- Reference Data
- Stocks
- Historical Data
- Cryptocurrency
- Agriculture
---
