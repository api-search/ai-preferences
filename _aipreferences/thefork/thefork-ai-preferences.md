---
api_specs:
- filename: thefork-customers-api-openapi.yml
  format: yaml
  label: TheFork Customers API
  slug: thefork-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-customers-api-openapi.yml
- filename: thefork-orders-api-openapi.yml
  format: yaml
  label: TheFork Orders API
  slug: thefork-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-orders-api-openapi.yml
- filename: thefork-reservations-api-openapi.yml
  format: yaml
  label: TheFork Reservations API
  slug: thefork-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-reservations-api-openapi.yml
- filename: thefork-reviews-api-openapi.yml
  format: yaml
  label: TheFork Reviews API
  slug: thefork-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-reviews-api-openapi.yml
- filename: thefork-booking-flow-api-openapi.yml
  format: yaml
  label: TheFork Booking flow API
  slug: thefork-booking-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-booking-flow-api-openapi.yml
- filename: thefork-create-api-openapi.yml
  format: yaml
  label: TheFork Create API
  slug: thefork-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-create-api-openapi.yml
- filename: thefork-data-api-openapi.yml
  format: yaml
  label: TheFork Data API
  slug: thefork-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-data-api-openapi.yml
- filename: thefork-logo-api-openapi.yml
  format: yaml
  label: TheFork Logo API
  slug: thefork-logo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-logo-api-openapi.yml
- filename: thefork-phone-api-openapi.yml
  format: yaml
  label: TheFork Phone API
  slug: thefork-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-phone-api-openapi.yml
- filename: thefork-review-flow-api-openapi.yml
  format: yaml
  label: TheFork Review flow API
  slug: thefork-review-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-review-flow-api-openapi.yml
- filename: thefork-1-api-openapi.yml
  format: yaml
  label: TheFork 1 API
  slug: thefork-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-1-api-openapi.yml
- filename: thefork-authentication-api-openapi.yml
  format: yaml
  label: TheFork Authentication API
  slug: thefork-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefork/openapi/thefork-authentication-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not use robots, spiders, scraping or other technology to access or use the TheFork Site to obtain any information beyond the Data made available to you via the TheFork Partners API;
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
    x-probed: https://www.thefork.com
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
name: TheFork
provenance_date: '2026-11-10'
provider_name: TheFork
provider_slug: thefork
slug: thefork-ai-preferences
source_date: '2026-11-10'
source_filename: thefork-ai-preferences.yml
source_heading: AI Preferences
source_page: https://docs.thefork.io/pdf/LaFourchette-Partners-API-Licence-2.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TheFork\naid: thefork\nurl: https://docs.thefork.io/pdf/LaFourchette-Partners-API-Licence-2.pdf\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you will not use robots, spiders, scraping or other technology to access or use the TheFork Site to obtain\n    any information beyond the Data made available to you via the TheFork Partners API;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.thefork.com\n"
source_yaml_url: https://artifacts.apis.io/thefork/ai-preferences/thefork-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from TheFork's own page on 2026-11-10.
synthetic: false
tags:
- Restaurant
- Reservations
- Booking
- Dining
- Point-of-Sale
- Marketplace
---
