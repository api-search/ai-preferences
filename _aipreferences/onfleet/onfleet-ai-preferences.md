---
api_specs:
- filename: onfleet-tasks-api-openapi.yml
  format: yaml
  label: Onfleet Tasks API
  slug: onfleet-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfleet/openapi/onfleet-tasks-api-openapi.yml
- filename: onfleet-workers-api-openapi.yml
  format: yaml
  label: Onfleet Workers API
  slug: onfleet-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfleet/openapi/onfleet-workers-api-openapi.yml
- filename: onfleet-route-plans-api-openapi.yml
  format: yaml
  label: Onfleet Route Plans API
  slug: onfleet-route-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfleet/openapi/onfleet-route-plans-api-openapi.yml
- filename: onfleet-orders-api-openapi.yml
  format: yaml
  label: Onfleet Orders API
  slug: onfleet-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfleet/openapi/onfleet-orders-api-openapi.yml
- filename: onfleet-organizations-api-openapi.yml
  format: yaml
  label: Onfleet Organizations & Teams API
  slug: onfleet-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfleet/openapi/onfleet-organizations-api-openapi.yml
- filename: onfleet-recipients-api-openapi.yml
  format: yaml
  label: Onfleet Recipients API
  slug: onfleet-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfleet/openapi/onfleet-recipients-api-openapi.yml
- filename: onfleet-destinations-api-openapi.yml
  format: yaml
  label: Onfleet Destinations API
  slug: onfleet-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfleet/openapi/onfleet-destinations-api-openapi.yml
- filename: onfleet-webhooks-api-openapi.yml
  format: yaml
  label: Onfleet Webhooks API
  slug: onfleet-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfleet/openapi/onfleet-webhooks-api-openapi.yml
- filename: onfleet-route-optimization-api-openapi.yml
  format: yaml
  label: Onfleet Route Optimization API
  slug: onfleet-route-optimization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfleet/openapi/onfleet-route-optimization-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Customer may not use the API in a manner--as reasonably determined by Onfleet--that exceeds reasonable request volume, constitutes excessive or abusive usage, or fails to comply with any part of the API.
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
    llms_txt_url: https://onfleet.com/llms.txt
    x-probed: https://www.onfleet.com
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
name: Onfleet
provenance_date: '2026-11-10'
provider_name: Onfleet
provider_slug: onfleet
slug: onfleet-ai-preferences
source_date: '2026-11-10'
source_filename: onfleet-ai-preferences.yml
source_heading: AI Preferences
source_page: https://onfleet.com:443/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Onfleet\naid: onfleet\nurl: https://onfleet.com:443/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Customer may not use the API in a manner--as reasonably determined by Onfleet--that exceeds reasonable request\n    volume, constitutes excessive or abusive usage, or fails to comply with any part of the API.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://onfleet.com/llms.txt\n  x-probed: https://www.onfleet.com\n"
source_yaml_url: https://artifacts.apis.io/onfleet/ai-preferences/onfleet-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Onfleet's own page on 2026-11-10.
synthetic: false
tags:
- Last Mile Delivery
- Logistics
- Fleet Management
- Dispatch
- Route Optimization
- Couriers
- Drivers
- Tracking
- Geocoding
- Webhook
- Artificial Intelligence
- Software-as-a-Service
- Delivery
---
