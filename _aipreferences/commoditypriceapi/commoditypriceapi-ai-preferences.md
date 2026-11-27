---
api_specs:
- filename: commoditypriceapi-commoditypriceapi-api-api-openapi.yml
  format: yaml
  label: CommodityPriceAPI CommodityPriceAPI API
  slug: commoditypriceapi-commoditypriceapi-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commoditypriceapi/openapi/commoditypriceapi-commoditypriceapi-api-api-openapi.yml
- filename: commoditypriceapi-rates-api-openapi.yml
  format: yaml
  label: CommodityPriceAPI Rates API
  slug: commoditypriceapi-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/commoditypriceapi/openapi/commoditypriceapi-rates-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape or bulk-extract the data other than through the APIs and within your plan limits.
  agent_onboarding:
    stance: prohibited
    text: Accounts created by automated means are not permitted and will be removed.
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
    llms_txt_url: https://commoditypriceapi.com/llms.txt
    x-probed: https://commoditypriceapi.com
  train_ai:
    stance: conditional
    text: use the data to build, train or operate a competing commodity price API, data feed or price database
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CommodityPriceAPI
provenance_date: '2026-11-09'
provider_name: CommodityPriceAPI
provider_slug: commoditypriceapi
slug: commoditypriceapi-ai-preferences
source_date: '2026-11-09'
source_filename: commoditypriceapi-ai-preferences.yml
source_heading: AI Preferences
source_page: https://commoditypriceapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CommodityPriceAPI\naid: commoditypriceapi\nurl: https://commoditypriceapi.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use the data to build, train or operate a competing commodity price API, data feed or price database\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts created by automated means are not permitted and will be removed.\nagent_actions:\n  stance: prohibited\n  text: scrape or bulk-extract the data other than through the APIs and within your plan limits.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://commoditypriceapi.com/llms.txt\n  x-probed: https://commoditypriceapi.com\n"
source_yaml_url: https://artifacts.apis.io/commoditypriceapi/ai-preferences/commoditypriceapi-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from CommodityPriceAPI's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Commodities
- Finance
- Real-Time
---
