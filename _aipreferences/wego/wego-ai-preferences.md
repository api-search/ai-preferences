---
api_specs:
- filename: wego-countries-api-openapi.yml
  format: yaml
  label: Wego Countries API
  slug: wego-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wego/openapi/wego-countries-api-openapi.yml
- filename: wego-feedback-api-openapi.yml
  format: yaml
  label: Wego Feedback API
  slug: wego-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wego/openapi/wego-feedback-api-openapi.yml
- filename: wego-flights-api-openapi.yml
  format: yaml
  label: Wego Flights API
  slug: wego-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wego/openapi/wego-flights-api-openapi.yml
- filename: wego-health-api-openapi.yml
  format: yaml
  label: Wego Health API
  slug: wego-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wego/openapi/wego-health-api-openapi.yml
- filename: wego-hotels-api-openapi.yml
  format: yaml
  label: Wego Hotels API
  slug: wego-hotels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wego/openapi/wego-hotels-api-openapi.yml
- filename: wego-places-api-openapi.yml
  format: yaml
  label: Wego Places API
  slug: wego-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wego/openapi/wego-places-api-openapi.yml
- filename: wego-user-api-openapi.yml
  format: yaml
  label: Wego User API
  slug: wego-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wego/openapi/wego-user-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: will not send automated queries of any sort to the Services.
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
    x-probed: https://www.wego.com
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
name: Wego
provenance_date: '2026-11-10'
provider_name: Wego
provider_slug: wego
slug: wego-ai-preferences
source_date: '2026-11-10'
source_filename: wego-ai-preferences.yml
source_heading: AI Preferences
source_page: https://company.wego.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wego\naid: wego\nurl: https://company.wego.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: will not send automated queries of any sort to the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.wego.com\n"
source_yaml_url: https://artifacts.apis.io/wego/ai-preferences/wego-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Wego's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Travel
- Flights
- Hotels
- Metasearch
- Booking
- Agent-Native
- Tourism
- Search
---
