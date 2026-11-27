---
api_specs:
- filename: litescrape-apple-api-openapi.yml
  format: yaml
  label: Litescrape Apple API
  slug: litescrape-apple-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litescrape/openapi/litescrape-apple-api-openapi.yml
- filename: litescrape-bing-api-openapi.yml
  format: yaml
  label: Litescrape Bing API
  slug: litescrape-bing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litescrape/openapi/litescrape-bing-api-openapi.yml
- filename: litescrape-duckduckgo-api-openapi.yml
  format: yaml
  label: Litescrape Duckduckgo API
  slug: litescrape-duckduckgo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litescrape/openapi/litescrape-duckduckgo-api-openapi.yml
- filename: litescrape-google-api-openapi.yml
  format: yaml
  label: Litescrape Google API
  slug: litescrape-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litescrape/openapi/litescrape-google-api-openapi.yml
- filename: litescrape-tripadvisor-api-openapi.yml
  format: yaml
  label: Litescrape Tripadvisor API
  slug: litescrape-tripadvisor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litescrape/openapi/litescrape-tripadvisor-api-openapi.yml
- filename: litescrape-yelp-api-openapi.yml
  format: yaml
  label: Litescrape Yelp API
  slug: litescrape-yelp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litescrape/openapi/litescrape-yelp-api-openapi.yml
- filename: litescrape-zeroclick-api-openapi.yml
  format: yaml
  label: Litescrape Zeroclick API
  slug: litescrape-zeroclick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/litescrape/openapi/litescrape-zeroclick-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: allowed
    text: an agent without a payment method can set one up there in the same session.
  agent_purchases:
    stance: allowed
    text: Agents can purchase autonomously or with their human's approval
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://litescrape.com/llms.txt
    x-probed: https://litescrape.com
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
name: Litescrape
provenance_date: '2026-11-09'
provider_name: Litescrape
provider_slug: litescrape
slug: litescrape-ai-preferences
source_date: '2026-11-09'
source_filename: litescrape-ai-preferences.yml
source_heading: AI Preferences
source_page: https://litescrape.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Litescrape\naid: litescrape\nurl: https://litescrape.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: an agent without a payment method can set one up there in the same session.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: allowed\n  text: Agents can purchase autonomously or with their human's approval\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://litescrape.com/llms.txt\n\
  \  x-probed: https://litescrape.com\n"
source_yaml_url: https://artifacts.apis.io/litescrape/ai-preferences/litescrape-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_purchases
summary_line: 2 quoted statements, read from Litescrape's own page on 2026-11-09.
synthetic: false
tags:
- Company
- SERP
- Web Scraping
- Search
- Google Maps
- Reviews
- Web Data
- MCP
---
