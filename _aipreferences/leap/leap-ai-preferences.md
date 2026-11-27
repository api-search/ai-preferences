---
api_specs:
- filename: leap-create-meters-api-openapi.yml
  format: yaml
  label: Leap create meters API
  slug: leap-create-meters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-create-meters-api-openapi.yml
- filename: leap-group-dispatches-api-openapi.yml
  format: yaml
  label: Leap Group Dispatches API
  slug: leap-group-dispatches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-group-dispatches-api-openapi.yml
- filename: leap-meter-details-api-openapi.yml
  format: yaml
  label: Leap Meter Details API
  slug: leap-meter-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-meter-details-api-openapi.yml
- filename: leap-meter-dispatches-api-openapi.yml
  format: yaml
  label: Leap Meter Dispatches API
  slug: leap-meter-dispatches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-meter-dispatches-api-openapi.yml
- filename: leap-meter-enrollment-api-openapi.yml
  format: yaml
  label: Leap meter enrollment API
  slug: leap-meter-enrollment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-meter-enrollment-api-openapi.yml
- filename: leap-nominations-api-openapi.yml
  format: yaml
  label: Leap Nominations API
  slug: leap-nominations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-nominations-api-openapi.yml
- filename: leap-performance-api-openapi.yml
  format: yaml
  label: Leap Performance API
  slug: leap-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-performance-api-openapi.yml
- filename: leap-provisional-assets-api-openapi.yml
  format: yaml
  label: Leap provisional assets API
  slug: leap-provisional-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-provisional-assets-api-openapi.yml
- filename: leap-revenue-api-openapi.yml
  format: yaml
  label: Leap Revenue API
  slug: leap-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-revenue-api-openapi.yml
- filename: leap-webhooks-api-openapi.yml
  format: yaml
  label: Leap Webhooks API
  slug: leap-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-webhooks-api-openapi.yml
- filename: leap-interval-data-upload-api-openapi.yml
  format: yaml
  label: Leap Interval Data Upload API
  slug: leap-interval-data-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leap/openapi/leap-interval-data-upload-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: access, search, or otherwise use any portion of the Services through the use of any engine, software, tool, agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software or search agents provided by Leap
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
    x-probed: https://www.leap.energy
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
name: Leap
provenance_date: '2026-11-09'
provider_name: Leap
provider_slug: leap
slug: leap-ai-preferences
source_date: '2026-11-09'
source_filename: leap-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.leap.energy/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Leap\naid: leap\nurl: https://www.leap.energy/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: access, search, or otherwise use any portion of the Services through the use of any engine, software, tool,\n    agent, device, or mechanism (including spiders, robots, crawlers, and data mining tools) other than the software\n    or search agents provided by Leap\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.leap.energy\n"
source_yaml_url: https://artifacts.apis.io/leap/ai-preferences/leap-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Leap's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Energy
- Electricity
- Virtual Power Plant
- Demand Response
- Distributed Energy Resources
- Grid Services
- Energy Markets
- Battery Storage
- EV Charging
- Smart Buildings
- Metering
- Webhook
- Climate Tech
---
