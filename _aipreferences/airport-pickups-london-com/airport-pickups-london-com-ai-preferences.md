---
api_specs:
- filename: airport-pickups-london-com-amend-booking-api-openapi.yml
  format: yaml
  label: Airport Pickups London Amend Booking API
  slug: airport-pickups-london-com-amend-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-pickups-london-com/openapi/airport-pickups-london-com-amend-booking-api-openapi.yml
- filename: airport-pickups-london-com-book-api-openapi.yml
  format: yaml
  label: Airport Pickups London Book API
  slug: airport-pickups-london-com-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-pickups-london-com/openapi/airport-pickups-london-com-book-api-openapi.yml
- filename: airport-pickups-london-com-cancel-booking-api-openapi.yml
  format: yaml
  label: Airport Pickups London Cancel Booking API
  slug: airport-pickups-london-com-cancel-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-pickups-london-com/openapi/airport-pickups-london-com-cancel-booking-api-openapi.yml
- filename: airport-pickups-london-com-lookup-booking-api-openapi.yml
  format: yaml
  label: Airport Pickups London Lookup Booking API
  slug: airport-pickups-london-com-lookup-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-pickups-london-com/openapi/airport-pickups-london-com-lookup-booking-api-openapi.yml
- filename: airport-pickups-london-com-quote-api-openapi.yml
  format: yaml
  label: Airport Pickups London Quote API
  slug: airport-pickups-london-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-pickups-london-com/openapi/airport-pickups-london-com-quote-api-openapi.yml
- filename: airport-pickups-london-com-track-api-openapi.yml
  format: yaml
  label: Airport Pickups London Track API
  slug: airport-pickups-london-com-track-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-pickups-london-com/openapi/airport-pickups-london-com-track-api-openapi.yml
- filename: airport-pickups-london-com-validate-flight-api-openapi.yml
  format: yaml
  label: Airport Pickups London Validate Flight API
  slug: airport-pickups-london-com-validate-flight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airport-pickups-london-com/openapi/airport-pickups-london-com-validate-flight-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: automated activity that disrupts or abuses the service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: An acknowledgement, payment receipt or statement generated independently by a third-party app or AI assistant is not an APL booking confirmation.
  ai_use:
    stance: allowed
    text: You may request a booking through our website, by phone, by WhatsApp, or through third-party apps and AI assistants, such as ChatGPT, Gemini or Claude, where a connection to our booking service is available.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.airport-pickups-london.com/llms.txt
    x-probed: https://airport-pickups-london.com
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
name: Airport Pickups London
provenance_date: '2026-11-09'
provider_name: Airport Pickups London
provider_slug: airport-pickups-london-com
slug: airport-pickups-london-com-ai-preferences
source_date: '2026-11-09'
source_filename: airport-pickups-london-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.airport-pickups-london.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Airport Pickups London\naid: airport-pickups-london-com\nurl: https://www.airport-pickups-london.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: You may request a booking through our website, by phone, by WhatsApp, or through third-party apps and AI\n    assistants, such as ChatGPT, Gemini or Claude, where a connection to our booking service is available.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: automated activity that disrupts or\
  \ abuses the service\nagent_purchases:\n  stance: conditional\n  text: An acknowledgement, payment receipt or statement generated independently by a third-party app or AI assistant\n    is not an APL booking confirmation.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.airport-pickups-london.com/llms.txt\n  x-probed: https://airport-pickups-london.com\n"
source_yaml_url: https://artifacts.apis.io/airport-pickups-london-com/ai-preferences/airport-pickups-london-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Airport Pickups London's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Airport
- Transport
- Taxi
- London
---
