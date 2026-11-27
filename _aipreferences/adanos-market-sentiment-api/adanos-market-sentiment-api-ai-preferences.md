---
api_specs:
- filename: adanos-market-sentiment-api-finance-sentiment-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Finance Sentiment API
  slug: adanos-market-sentiment-api-finance-sentiment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-finance-sentiment-api-openapi.yml
- filename: adanos-market-sentiment-api-health-check-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Health Check API
  slug: adanos-market-sentiment-api-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-health-check-api-openapi.yml
- filename: adanos-market-sentiment-api-news-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API News Stocks API
  slug: adanos-market-sentiment-api-news-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-news-stocks-api-openapi.yml
- filename: adanos-market-sentiment-api-polymarket-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Polymarket Stocks API
  slug: adanos-market-sentiment-api-polymarket-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-polymarket-stocks-api-openapi.yml
- filename: adanos-market-sentiment-api-reddit-crypto-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Reddit Crypto API
  slug: adanos-market-sentiment-api-reddit-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-reddit-crypto-api-openapi.yml
- filename: adanos-market-sentiment-api-reddit-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Reddit Stocks API
  slug: adanos-market-sentiment-api-reddit-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-reddit-stocks-api-openapi.yml
- filename: adanos-market-sentiment-api-x-twitter-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API X/Twitter Stocks API
  slug: adanos-market-sentiment-api-x-twitter-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-x-twitter-stocks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: a private automated trading or research bot used solely with your own capital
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
    content_signals: true
    llms_txt_url: https://adanos.org/llms.txt
    x-probed: https://adanos.org
  train_ai:
    stance: conditional
    text: use API Data to train or operate a competing market-data service where doing so would reproduce or substitute a substantial part of the Service
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Adanos Market Sentiment API
provenance_date: '2026-11-09'
provider_name: Adanos Market Sentiment API
provider_slug: adanos-market-sentiment-api
slug: adanos-market-sentiment-api-ai-preferences
source_date: '2026-11-09'
source_filename: adanos-market-sentiment-api-ai-preferences.yml
source_heading: AI Preferences
source_page: https://adanos.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Adanos Market Sentiment API\naid: adanos-market-sentiment-api\nurl: https://adanos.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use API Data to train or operate a competing market-data service where doing so would reproduce or substitute\n    a substantial part of the Service\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: a private automated trading or research bot used solely with your own capital\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://adanos.org/llms.txt\n  x-probed: https://adanos.org\n"
source_yaml_url: https://artifacts.apis.io/adanos-market-sentiment-api/ai-preferences/adanos-market-sentiment-api-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Adanos Market Sentiment API's own page on 2026-11-09.
synthetic: false
tags:
- Markets
- Sentiment
- Stocks
- Cryptocurrency
- Finance
- Trading
- Social Data
- News
- Prediction Markets
- Reddit
- X / Twitter
- Polymarket
- AI Agents
- REST API
- OpenAPI
- Llms.txt
- Agent Skills
---
