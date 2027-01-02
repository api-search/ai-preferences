---
api_specs:
- filename: nowsta-clients-api-openapi.yml
  format: yaml
  label: Nowsta Clients API
  slug: nowsta-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowsta/openapi/nowsta-clients-api-openapi.yml
- filename: nowsta-events-api-openapi.yml
  format: yaml
  label: Nowsta Events API
  slug: nowsta-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowsta/openapi/nowsta-events-api-openapi.yml
- filename: nowsta-positions-api-openapi.yml
  format: yaml
  label: Nowsta Positions API
  slug: nowsta-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowsta/openapi/nowsta-positions-api-openapi.yml
- filename: nowsta-uniforms-api-openapi.yml
  format: yaml
  label: Nowsta Uniforms API
  slug: nowsta-uniforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowsta/openapi/nowsta-uniforms-api-openapi.yml
- filename: nowsta-venues-api-openapi.yml
  format: yaml
  label: Nowsta Venues API
  slug: nowsta-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowsta/openapi/nowsta-venues-api-openapi.yml
- filename: nowsta-workers-api-openapi.yml
  format: yaml
  label: Nowsta Workers API
  slug: nowsta-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nowsta/openapi/nowsta-workers-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using any automated system, including “robots,” “spiders,” “offline readers,” etc., to access the Platform in a manner that sends more request messages to the Nowsta servers than a human can reasonably produce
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
    x-probed: https://www.nowsta.com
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
name: Nowsta
provenance_date: '2026-11-10'
provider_name: Nowsta
provider_slug: nowsta
slug: nowsta-ai-preferences
source_date: '2026-11-10'
source_filename: nowsta-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.nowsta.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Nowsta\naid: nowsta\nurl: https://www.nowsta.com/terms-and-conditions/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using any automated system, including “robots,” “spiders,” “offline readers,” etc., to access the Platform\n    in a manner that sends more request messages to the Nowsta servers than a human can reasonably produce\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.nowsta.com\n"
source_yaml_url: https://artifacts.apis.io/nowsta/ai-preferences/nowsta-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Nowsta's own page on 2026-11-10.
synthetic: false
tags:
- Workforce Management
- Staff Scheduling
- Shift Scheduling
- Time and Attendance
- Hourly Workforce
- Gig Work
- Event Staffing
- Hospitality
- Staffing Agency
- Vendor Management
- Payroll
- Human Resources
---
