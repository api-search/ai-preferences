---
api_specs:
- filename: stubhub-addressess-api-openapi.yml
  format: yaml
  label: StubHub Addressess API
  slug: stubhub-addressess-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubhub/openapi/stubhub-addressess-api-openapi.yml
- filename: stubhub-categories-api-openapi.yml
  format: yaml
  label: StubHub Categories API
  slug: stubhub-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubhub/openapi/stubhub-categories-api-openapi.yml
- filename: stubhub-e-tickets-api-openapi.yml
  format: yaml
  label: StubHub E-Tickets API
  slug: stubhub-e-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubhub/openapi/stubhub-e-tickets-api-openapi.yml
- filename: stubhub-events-api-openapi.yml
  format: yaml
  label: StubHub Events API
  slug: stubhub-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubhub/openapi/stubhub-events-api-openapi.yml
- filename: stubhub-listingconstraints-api-openapi.yml
  format: yaml
  label: StubHub ListingConstraints API
  slug: stubhub-listingconstraints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubhub/openapi/stubhub-listingconstraints-api-openapi.yml
- filename: stubhub-payments-api-openapi.yml
  format: yaml
  label: StubHub Payments API
  slug: stubhub-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubhub/openapi/stubhub-payments-api-openapi.yml
- filename: stubhub-sales-api-openapi.yml
  format: yaml
  label: StubHub Sales API
  slug: stubhub-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubhub/openapi/stubhub-sales-api-openapi.yml
- filename: stubhub-sellerevents-api-openapi.yml
  format: yaml
  label: StubHub SellerEvents API
  slug: stubhub-sellerevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubhub/openapi/stubhub-sellerevents-api-openapi.yml
- filename: stubhub-sellerlistings-api-openapi.yml
  format: yaml
  label: StubHub SellerListings API
  slug: stubhub-sellerlistings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubhub/openapi/stubhub-sellerlistings-api-openapi.yml
- filename: stubhub-shipments-api-openapi.yml
  format: yaml
  label: StubHub Shipments API
  slug: stubhub-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubhub/openapi/stubhub-shipments-api-openapi.yml
- filename: stubhub-ticketholders-api-openapi.yml
  format: yaml
  label: StubHub TicketHolders API
  slug: stubhub-ticketholders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubhub/openapi/stubhub-ticketholders-api-openapi.yml
- filename: stubhub-user-api-openapi.yml
  format: yaml
  label: StubHub User API
  slug: stubhub-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubhub/openapi/stubhub-user-api-openapi.yml
- filename: stubhub-venues-api-openapi.yml
  format: yaml
  label: StubHub Venues API
  slug: stubhub-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubhub/openapi/stubhub-venues-api-openapi.yml
- filename: stubhub-webhooks-api-openapi.yml
  format: yaml
  label: StubHub Webhooks API
  slug: stubhub-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubhub/openapi/stubhub-webhooks-api-openapi.yml
- filename: stubhub-payment-methods-api-openapi.yml
  format: yaml
  label: StubHub Payment Methods API
  slug: stubhub-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stubhub/openapi/stubhub-payment-methods-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper or other automated means to access our Site or Services for any purpose without our express written permission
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
    x-probed: https://www.stubhub.com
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
name: StubHub
provenance_date: '2026-11-10'
provider_name: StubHub
provider_slug: stubhub
slug: stubhub-ai-preferences
source_date: '2026-11-10'
source_filename: stubhub-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.stubhub.com/legal/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: StubHub\naid: stubhub\nurl: https://www.stubhub.com/legal/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper or other automated means to access our Site or Services for any purpose without\n    our express written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://www.stubhub.com\n"
source_yaml_url: https://artifacts.apis.io/stubhub/ai-preferences/stubhub-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from StubHub's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Marketplace
- Ticketing
- Event
- Live Events
- Secondary Market
- E-Commerce
- Sports
- Concerts
---
