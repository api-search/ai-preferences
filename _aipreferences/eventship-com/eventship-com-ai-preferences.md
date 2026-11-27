---
api_specs:
- filename: eventship-com-attendees-api-openapi.yml
  format: yaml
  label: Eventship Attendees API
  slug: eventship-com-attendees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-attendees-api-openapi.yml
- filename: eventship-com-broadcast-api-openapi.yml
  format: yaml
  label: Eventship Broadcast API
  slug: eventship-com-broadcast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-broadcast-api-openapi.yml
- filename: eventship-com-events-api-openapi.yml
  format: yaml
  label: Eventship Events API
  slug: eventship-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-events-api-openapi.yml
- filename: eventship-com-hubs-api-openapi.yml
  format: yaml
  label: Eventship Hubs API
  slug: eventship-com-hubs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-hubs-api-openapi.yml
- filename: eventship-com-questions-api-openapi.yml
  format: yaml
  label: Eventship Questions API
  slug: eventship-com-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-questions-api-openapi.yml
- filename: eventship-com-registration-api-openapi.yml
  format: yaml
  label: Eventship Registration API
  slug: eventship-com-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-registration-api-openapi.yml
- filename: eventship-com-speakers-api-openapi.yml
  format: yaml
  label: Eventship Speakers API
  slug: eventship-com-speakers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-speakers-api-openapi.yml
- filename: eventship-com-ticket-types-api-openapi.yml
  format: yaml
  label: Eventship Ticket Types API
  slug: eventship-com-ticket-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventship-com/openapi/eventship-com-ticket-types-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scraping or bulk-downloading data beyond what is necessary for event management
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Content you submit to the Service — including event descriptions, profile information, and registration answers — may be processed by AI to provide these features.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://eventship.com/llms.txt
    x-probed: https://eventship.com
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
name: Eventship
provenance_date: '2026-11-09'
provider_name: Eventship
provider_slug: eventship-com
slug: eventship-com-ai-preferences
source_date: '2026-11-09'
source_filename: eventship-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://eventship.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Eventship\naid: eventship-com\nurl: https://eventship.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Content you submit to the Service — including event descriptions, profile information, and registration\n    answers — may be processed by AI to provide these features.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scraping or bulk-downloading data beyond what is necessary for event management\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://eventship.com/llms.txt\n  x-probed: https://eventship.com\n"
source_yaml_url: https://artifacts.apis.io/eventship-com/ai-preferences/eventship-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Eventship's own page on 2026-11-09.
synthetic: false
tags:
- Event
- Attendees
- Ticketing
- Event Management
---
