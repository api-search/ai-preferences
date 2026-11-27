---
api_specs:
- filename: headout-booking-api-openapi.yml
  format: yaml
  label: HeadOut Booking API
  slug: headout-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/headout/openapi/headout-booking-api-openapi.yml
- filename: headout-categories-api-openapi.yml
  format: yaml
  label: HeadOut Categories API
  slug: headout-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/headout/openapi/headout-categories-api-openapi.yml
- filename: headout-collections-api-openapi.yml
  format: yaml
  label: HeadOut Collections API
  slug: headout-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/headout/openapi/headout-collections-api-openapi.yml
- filename: headout-inventory-api-openapi.yml
  format: yaml
  label: HeadOut Inventory API
  slug: headout-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/headout/openapi/headout-inventory-api-openapi.yml
- filename: headout-products-api-openapi.yml
  format: yaml
  label: HeadOut Products API
  slug: headout-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/headout/openapi/headout-products-api-openapi.yml
- filename: headout-subcategories-api-openapi.yml
  format: yaml
  label: HeadOut Subcategories API
  slug: headout-subcategories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/headout/openapi/headout-subcategories-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, monitor or copy any Website Content using any robot; spider, scraper or other automated means or any manual process to access, scrape, index, retrieve or otherwise use the Website or any Website Content for any purpose without our express written permission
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
    x-probed: https://headout.com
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
name: HeadOut
provenance_date: '2026-11-09'
provider_name: HeadOut
provider_slug: headout
slug: headout-ai-preferences
source_date: '2026-11-09'
source_filename: headout-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.headout.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: HeadOut\naid: headout\nurl: https://www.headout.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access, monitor or copy any Website Content using any robot; spider, scraper or other automated means or\n    any manual process to access, scrape, index, retrieve or otherwise use the Website or any Website Content for\n    any purpose without our express written permission\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://headout.com\n"
source_yaml_url: https://artifacts.apis.io/headout/ai-preferences/headout-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from HeadOut's own page on 2026-11-09.
synthetic: false
tags:
- Travel
- Tours and Activities
- Experience
- Attractions
- Ticketing
- Booking
- Marketplace
- Partner API
- Affiliates
- Event
---
