---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Customer may not (and may not have a third-party do so on its behalf) perform manual or automated penetration tests, vulnerability assessments, scans, or similar computer system tests of any nature on TravelClick’s systems without the prior written approval of TravelClick.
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
    x-probed: https://www.amadeus-hospitality.com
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
name: TravelClick (Amadeus)
provenance_date: '2026-11-10'
provider_name: TravelClick (Amadeus)
provider_slug: travelclick-amadeus
slug: travelclick-amadeus-ai-preferences
source_date: '2026-11-10'
source_filename: travelclick-amadeus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.amadeus-hospitality.com/travelclick-legal/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TravelClick (Amadeus)\naid: travelclick-amadeus\nurl: https://www.amadeus-hospitality.com/travelclick-legal/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Customer may not (and may not have a third-party do so on its behalf) perform manual or automated penetration\n    tests, vulnerability assessments, scans, or similar computer system tests of any nature\
  \ on TravelClick’s systems\n    without the prior written approval of TravelClick.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.amadeus-hospitality.com\n"
source_yaml_url: https://artifacts.apis.io/travelclick-amadeus/ai-preferences/travelclick-amadeus-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from TravelClick (Amadeus)'s own page on 2026-11-10.
synthetic: false
tags:
- Company
- Ai Apps
- Hospitality
- Hotels
- Travel
- Booking Engine
- Reservations
- Distribution
- Central Reservation System
- OAuth
- Authentication
---
