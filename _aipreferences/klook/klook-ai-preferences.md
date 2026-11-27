---
api_specs:
- filename: klook-availability-api-openapi.yml
  format: yaml
  label: Klook Availability API
  slug: klook-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klook/openapi/klook-availability-api-openapi.yml
- filename: klook-bookings-api-openapi.yml
  format: yaml
  label: Klook Bookings API
  slug: klook-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klook/openapi/klook-bookings-api-openapi.yml
- filename: klook-products-api-openapi.yml
  format: yaml
  label: Klook Products API
  slug: klook-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klook/openapi/klook-products-api-openapi.yml
- filename: klook-supplier-api-openapi.yml
  format: yaml
  label: Klook Supplier API
  slug: klook-supplier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klook/openapi/klook-supplier-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use manual or automated software, devices, or other processes to "crawl," "scrape," or "spider" any page of the Klook Platform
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
    llms_txt_url: https://www.klook.com/llms.txt
    x-probed: https://www.klook.com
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
name: Klook
provenance_date: '2026-11-09'
provider_name: Klook
provider_slug: klook
slug: klook-ai-preferences
source_date: '2026-11-09'
source_filename: klook-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.klook.com/conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Klook\naid: klook\nurl: https://www.klook.com/conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use manual or automated software, devices, or other processes to \"crawl,\" \"scrape,\" or \"spider\" any page\n    of the Klook Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.klook.com/llms.txt\n\
  \  x-probed: https://www.klook.com\n"
source_yaml_url: https://artifacts.apis.io/klook/ai-preferences/klook-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Klook's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Marketplace
- Travel
- Tours and Activities
- Booking
- Experience
- Distribution
- OCTO
- Hospitality
---
