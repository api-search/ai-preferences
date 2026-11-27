---
api_specs:
- filename: qminder-appointments-api-openapi.yml
  format: yaml
  label: Qminder Appointments API
  slug: qminder-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qminder/openapi/qminder-appointments-api-openapi.yml
- filename: qminder-input-fields-api-openapi.yml
  format: yaml
  label: Qminder Input Fields API
  slug: qminder-input-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qminder/openapi/qminder-input-fields-api-openapi.yml
- filename: qminder-lines-api-openapi.yml
  format: yaml
  label: Qminder Lines API
  slug: qminder-lines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qminder/openapi/qminder-lines-api-openapi.yml
- filename: qminder-locations-api-openapi.yml
  format: yaml
  label: Qminder Locations API
  slug: qminder-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qminder/openapi/qminder-locations-api-openapi.yml
- filename: qminder-tickets-api-openapi.yml
  format: yaml
  label: Qminder Tickets API
  slug: qminder-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qminder/openapi/qminder-tickets-api-openapi.yml
- filename: qminder-users-api-openapi.yml
  format: yaml
  label: Qminder Users API
  slug: qminder-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qminder/openapi/qminder-users-api-openapi.yml
- filename: qminder-webhooks-api-openapi.yml
  format: yaml
  label: Qminder Webhooks API
  slug: qminder-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qminder/openapi/qminder-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any automated system, including without limitation "robots", "spiders", or "offline readers", to access the Qminder Service in a manner that sends more request messages to the Qminder Service than a human can reasonably produce in the same period of time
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
    llms_txt_url: https://www.qminder.com/llms.txt
    x-probed: https://www.qminder.com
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
name: Qminder
provenance_date: '2026-11-10'
provider_name: Qminder
provider_slug: qminder
slug: qminder-ai-preferences
source_date: '2026-11-10'
source_filename: qminder-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.qminder.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Qminder\naid: qminder\nurl: https://www.qminder.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any automated system, including without limitation \"robots\", \"spiders\", or \"offline readers\", to access\n    the Qminder Service in a manner that sends more request messages to the Qminder Service than a human can reasonably\n    produce in the same period\
  \ of time\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.qminder.com/llms.txt\n  x-probed: https://www.qminder.com\n"
source_yaml_url: https://artifacts.apis.io/qminder/ai-preferences/qminder-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Qminder's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Queue Management
- Appointment Scheduling
- Visitor Management
- Customer Experience
- REST
- GraphQL
- Webhook
- Software-as-a-Service
- Scheduling
---
