---
api_specs:
- filename: cruise-itinerary-com-bulk-exports-api-openapi.yml
  format: yaml
  label: cruise-itinerary-com Bulk exports API
  slug: cruise-itinerary-com-bulk-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cruise-itinerary-com/openapi/cruise-itinerary-com-bulk-exports-api-openapi.yml
- filename: cruise-itinerary-com-changes-api-openapi.yml
  format: yaml
  label: cruise-itinerary-com Changes API
  slug: cruise-itinerary-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cruise-itinerary-com/openapi/cruise-itinerary-com-changes-api-openapi.yml
- filename: cruise-itinerary-com-cruise-itinerary-data-api-api-openapi.yml
  format: yaml
  label: cruise-itinerary-com Cruise Itinerary Data API
  slug: cruise-itinerary-com-cruise-itinerary-data-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cruise-itinerary-com/openapi/cruise-itinerary-com-cruise-itinerary-data-api-api-openapi.yml
- filename: cruise-itinerary-com-price-index-api-openapi.yml
  format: yaml
  label: cruise-itinerary-com Price index API
  slug: cruise-itinerary-com-price-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cruise-itinerary-com/openapi/cruise-itinerary-com-price-index-api-openapi.yml
- filename: cruise-itinerary-com-reference-data-api-openapi.yml
  format: yaml
  label: cruise-itinerary-com Reference data API
  slug: cruise-itinerary-com-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cruise-itinerary-com/openapi/cruise-itinerary-com-reference-data-api-openapi.yml
- filename: cruise-itinerary-com-resolver-api-openapi.yml
  format: yaml
  label: cruise-itinerary-com Resolver API
  slug: cruise-itinerary-com-resolver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cruise-itinerary-com/openapi/cruise-itinerary-com-resolver-api-openapi.yml
- filename: cruise-itinerary-com-sailings-api-openapi.yml
  format: yaml
  label: cruise-itinerary-com Sailings API
  slug: cruise-itinerary-com-sailings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cruise-itinerary-com/openapi/cruise-itinerary-com-sailings-api-openapi.yml
- filename: cruise-itinerary-com-service-api-openapi.yml
  format: yaml
  label: cruise-itinerary-com Service API
  slug: cruise-itinerary-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cruise-itinerary-com/openapi/cruise-itinerary-com-service-api-openapi.yml
- filename: cruise-itinerary-com-ships-and-ports-api-openapi.yml
  format: yaml
  label: cruise-itinerary-com Ships and ports API
  slug: cruise-itinerary-com-ships-and-ports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cruise-itinerary-com/openapi/cruise-itinerary-com-ships-and-ports-api-openapi.yml
claim_count: 1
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
    stance: allowed
    text: The Trip Pass is a single payment of $19 for 30 days of access through AI apps connected to your account
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cruise-itinerary.com/llms.txt
    x-probed: https://cruise-itinerary.com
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
name: cruise-itinerary-com
provenance_date: '2026-11-09'
provider_name: cruise-itinerary-com
provider_slug: cruise-itinerary-com
slug: cruise-itinerary-com-ai-preferences
source_date: '2026-11-09'
source_filename: cruise-itinerary-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cruise-itinerary.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: cruise-itinerary-com\naid: cruise-itinerary-com\nurl: https://cruise-itinerary.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Trip Pass is a single payment of $19 for 30 days of access through AI apps connected to your account\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cruise-itinerary.com/llms.txt\n\
  \  x-probed: https://cruise-itinerary.com\n"
source_yaml_url: https://artifacts.apis.io/cruise-itinerary-com/ai-preferences/cruise-itinerary-com-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from cruise-itinerary-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Travel
- Data
- Cruise
---
