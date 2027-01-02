---
api_specs:
- filename: traveloka-1-1-content-hotel-room-api-openapi.yml
  format: yaml
  label: Traveloka 1.1 Content - Hotel & Room API
  slug: traveloka-1-1-content-hotel-room-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-1-1-content-hotel-room-api-openapi.yml
- filename: traveloka-2-1-search-hotellist-api-openapi.yml
  format: yaml
  label: Traveloka 2.1 Search - HotelList API
  slug: traveloka-2-1-search-hotellist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-2-1-search-hotellist-api-openapi.yml
- filename: traveloka-2-2-search-roomlist-api-openapi.yml
  format: yaml
  label: Traveloka 2.2 Search - RoomList API
  slug: traveloka-2-2-search-roomlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-2-2-search-roomlist-api-openapi.yml
- filename: traveloka-2-3-search-bulkroomlist-api-openapi.yml
  format: yaml
  label: Traveloka 2.3 Search - BulkRoomList API
  slug: traveloka-2-3-search-bulkroomlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-2-3-search-bulkroomlist-api-openapi.yml
- filename: traveloka-3-1-booking-book-api-openapi.yml
  format: yaml
  label: Traveloka 3.1 Booking - Book API
  slug: traveloka-3-1-booking-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-3-1-booking-book-api-openapi.yml
- filename: traveloka-3-2-booking-issuecheck-api-openapi.yml
  format: yaml
  label: Traveloka 3.2 Booking - IssueCheck API
  slug: traveloka-3-2-booking-issuecheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-3-2-booking-issuecheck-api-openapi.yml
- filename: traveloka-3-3-booking-issue-api-openapi.yml
  format: yaml
  label: Traveloka 3.3 Booking - Issue API
  slug: traveloka-3-3-booking-issue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-3-3-booking-issue-api-openapi.yml
- filename: traveloka-3-4-booking-bookingsummary-api-openapi.yml
  format: yaml
  label: Traveloka 3.4 Booking - BookingSummary API
  slug: traveloka-3-4-booking-bookingsummary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-3-4-booking-bookingsummary-api-openapi.yml
- filename: traveloka-3-5-booking-cancel-api-openapi.yml
  format: yaml
  label: Traveloka 3.5 Booking - Cancel API
  slug: traveloka-3-5-booking-cancel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-3-5-booking-cancel-api-openapi.yml
- filename: traveloka-authorization-api-openapi.yml
  format: yaml
  label: Traveloka Authorization API
  slug: traveloka-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-authorization-api-openapi.yml
- filename: traveloka-booking-api-openapi.yml
  format: yaml
  label: Traveloka Booking API
  slug: traveloka-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-booking-api-openapi.yml
- filename: traveloka-content-api-openapi.yml
  format: yaml
  label: Traveloka Content API
  slug: traveloka-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-content-api-openapi.yml
- filename: traveloka-discovery-optional-api-openapi.yml
  format: yaml
  label: Traveloka Discovery (Optional) API
  slug: traveloka-discovery-optional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-discovery-optional-api-openapi.yml
- filename: traveloka-rate-api-openapi.yml
  format: yaml
  label: Traveloka Rate API
  slug: traveloka-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-rate-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, monitor or copy any Material on the Site using technology, software, or any program either manually or automatically for any purpose without written permission from Traveloka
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
    llms_txt_url: https://www.traveloka.com/llms.txt
    x-probed: https://www.traveloka.com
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
name: Traveloka
provenance_date: '2026-11-10'
provider_name: Traveloka
provider_slug: traveloka
slug: traveloka-ai-preferences
source_date: '2026-11-10'
source_filename: traveloka-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.traveloka.com/en-id/termsandconditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Traveloka\naid: traveloka\nurl: https://www.traveloka.com/en-id/termsandconditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access, monitor or copy any Material on the Site using technology, software, or any program either manually\n    or automatically for any purpose without written permission from Traveloka\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n\
  \  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.traveloka.com/llms.txt\n  x-probed: https://www.traveloka.com\n"
source_yaml_url: https://artifacts.apis.io/traveloka/ai-preferences/traveloka-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Traveloka's own page on 2026-11-10.
synthetic: false
tags:
- Travel
- Online Travel Agency
- Accommodation
- Hotel Booking
- Flights
- Activities
- Hospitality
- Distribution
- Channel Manager
- Open Travel
- Southeast Asia
- Indonesia
- Hotels
---
