---
api_specs:
- filename: redfin-csv-export-api-openapi.yml
  format: yaml
  label: Redfin CSV Export API
  slug: redfin-csv-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redfin/openapi/redfin-csv-export-api-openapi.yml
- filename: redfin-market-tracker-api-openapi.yml
  format: yaml
  label: Redfin Market Tracker API
  slug: redfin-market-tracker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redfin/openapi/redfin-market-tracker-api-openapi.yml
- filename: redfin-market-trends-api-openapi.yml
  format: yaml
  label: Redfin Market Trends API
  slug: redfin-market-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redfin/openapi/redfin-market-trends-api-openapi.yml
- filename: redfin-neighborhood-api-openapi.yml
  format: yaml
  label: Redfin Neighborhood API
  slug: redfin-neighborhood-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redfin/openapi/redfin-neighborhood-api-openapi.yml
- filename: redfin-property-details-api-openapi.yml
  format: yaml
  label: Redfin Property Details API
  slug: redfin-property-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redfin/openapi/redfin-property-details-api-openapi.yml
- filename: redfin-search-api-openapi.yml
  format: yaml
  label: Redfin Search API
  slug: redfin-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redfin/openapi/redfin-search-api-openapi.yml
- filename: redfin-valuation-api-openapi.yml
  format: yaml
  label: Redfin Valuation API
  slug: redfin-valuation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redfin/openapi/redfin-valuation-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not automatedly crawl or query the Services for any purpose or by any means (including, without limitation, screen and database scraping, spiders, robots, crawlers and any other automated activity with the purpose of obtaining information from the Services) unless you have received prior express written permission from the applicable Redfin Company.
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
    x-probed: https://www.redfin.com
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
name: Redfin
provenance_date: '2026-11-10'
provider_name: Redfin
provider_slug: redfin
slug: redfin-ai-preferences
source_date: '2026-11-10'
source_filename: redfin-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.redfin.com/about/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Redfin\naid: redfin\nurl: https://www.redfin.com/about/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not automatedly crawl or query the Services for any purpose or by any means (including, without\n    limitation, screen and database scraping, spiders, robots, crawlers and any other automated activity with the\n    purpose of obtaining information from the\
  \ Services) unless you have received prior express written permission\n    from the applicable Redfin Company.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.redfin.com\n"
source_yaml_url: https://artifacts.apis.io/redfin/ai-preferences/redfin-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Redfin's own page on 2026-11-10.
synthetic: false
tags:
- CSV Export
- GIS
- Home Values
- Housing Market
- Listings
- Property Data
- Real Estate
---
