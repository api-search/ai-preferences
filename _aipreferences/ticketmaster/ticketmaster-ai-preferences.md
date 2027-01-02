---
api_specs:
- filename: ticketmaster-availability-api-openapi.yml
  format: yaml
  label: Ticketmaster Availability API
  slug: ticketmaster-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-availability-api-openapi.yml
- filename: ticketmaster-offerings-api-openapi.yml
  format: yaml
  label: Ticketmaster Offerings API
  slug: ticketmaster-offerings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-offerings-api-openapi.yml
- filename: ticketmaster-attractions-api-openapi.yml
  format: yaml
  label: Ticketmaster Attractions API
  slug: ticketmaster-attractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-attractions-api-openapi.yml
- filename: ticketmaster-classifications-api-openapi.yml
  format: yaml
  label: Ticketmaster Classifications API
  slug: ticketmaster-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-classifications-api-openapi.yml
- filename: ticketmaster-events-api-openapi.yml
  format: yaml
  label: Ticketmaster Events API
  slug: ticketmaster-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-events-api-openapi.yml
- filename: ticketmaster-suggestions-api-openapi.yml
  format: yaml
  label: Ticketmaster Suggestions API
  slug: ticketmaster-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-suggestions-api-openapi.yml
- filename: ticketmaster-venues-api-openapi.yml
  format: yaml
  label: Ticketmaster Venues API
  slug: ticketmaster-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/ticketmaster-venues-api-openapi.yml
- filename: live-nation-entertainment-attractions-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Attractions API
  slug: live-nation-entertainment-attractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-attractions-api-openapi.yml
- filename: live-nation-entertainment-classifications-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Classifications API
  slug: live-nation-entertainment-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-classifications-api-openapi.yml
- filename: live-nation-entertainment-events-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Events API
  slug: live-nation-entertainment-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-events-api-openapi.yml
- filename: live-nation-entertainment-venues-api-openapi.yml
  format: yaml
  label: Ticketmaster Discovery Venues API
  slug: live-nation-entertainment-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketmaster/openapi/live-nation-entertainment-venues-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: we reserve the right to rate limit or block applications that make a large number of calls to the API that are not primarily in response to direct user actions.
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
    x-probed: https://www.ticketmaster.com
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
name: Ticketmaster
provenance_date: '2026-11-10'
provider_name: Ticketmaster
provider_slug: ticketmaster
slug: ticketmaster-ai-preferences
source_date: '2026-11-10'
source_filename: ticketmaster-ai-preferences.yml
source_heading: AI Preferences
source_page: https://developer.ticketmaster.com/support/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ticketmaster\naid: ticketmaster\nurl: https://developer.ticketmaster.com/support/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: we reserve the right to rate limit or block applications that make a large number of calls to the API that\n    are not primarily in response to direct user actions.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.ticketmaster.com\n"
source_yaml_url: https://artifacts.apis.io/ticketmaster/ai-preferences/ticketmaster-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Ticketmaster's own page on 2026-11-10.
synthetic: false
tags:
- Commerce
- Concerts
- Entertainment
- Event
- Sports
- Ticketing
- Venues
---
