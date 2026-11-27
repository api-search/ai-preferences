---
api_specs:
- filename: sheeva-authentication-api-openapi.yml
  format: yaml
  label: Sheeva Authentication API
  slug: sheeva-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-authentication-api-openapi.yml
- filename: sheeva-credit-cards-api-openapi.yml
  format: yaml
  label: Sheeva Credit Cards API
  slug: sheeva-credit-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-credit-cards-api-openapi.yml
- filename: sheeva-driver-alerts-api-openapi.yml
  format: yaml
  label: Sheeva Driver Alerts API
  slug: sheeva-driver-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-driver-alerts-api-openapi.yml
- filename: sheeva-driver-api-openapi.yml
  format: yaml
  label: Sheeva Driver API
  slug: sheeva-driver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-driver-api-openapi.yml
- filename: sheeva-feedback-api-openapi.yml
  format: yaml
  label: Sheeva Feedback API
  slug: sheeva-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-feedback-api-openapi.yml
- filename: sheeva-loyalty-api-openapi.yml
  format: yaml
  label: Sheeva Loyalty API
  slug: sheeva-loyalty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-loyalty-api-openapi.yml
- filename: sheeva-parking-api-openapi.yml
  format: yaml
  label: Sheeva Parking API
  slug: sheeva-parking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-parking-api-openapi.yml
- filename: sheeva-payments-api-openapi.yml
  format: yaml
  label: Sheeva Payments API
  slug: sheeva-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-payments-api-openapi.yml
- filename: sheeva-service-hubs-points-of-interest-api-openapi.yml
  format: yaml
  label: Sheeva Service Hubs (Points Of Interest) API
  slug: sheeva-service-hubs-points-of-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-service-hubs-points-of-interest-api-openapi.yml
- filename: sheeva-session-api-openapi.yml
  format: yaml
  label: Sheeva Session API
  slug: sheeva-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-session-api-openapi.yml
- filename: sheeva-transactions-api-openapi.yml
  format: yaml
  label: Sheeva Transactions API
  slug: sheeva-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-transactions-api-openapi.yml
- filename: sheeva-upi-api-openapi.yml
  format: yaml
  label: Sheeva UPI API
  slug: sheeva-upi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-upi-api-openapi.yml
- filename: sheeva-vehicle-api-openapi.yml
  format: yaml
  label: Sheeva Vehicle API
  slug: sheeva-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-vehicle-api-openapi.yml
- filename: sheeva-vehicle-events-api-openapi.yml
  format: yaml
  label: Sheeva Vehicle Events API
  slug: sheeva-vehicle-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-vehicle-events-api-openapi.yml
- filename: sheeva-webhooks-api-openapi.yml
  format: yaml
  label: Sheeva Webhooks API
  slug: sheeva-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sheeva/openapi/sheeva-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use any robot, spider or other intelligent agent software or device to access or monitor the Platform in any manner;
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
    x-probed: https://sheeva.ai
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
name: Sheeva
provenance_date: '2026-11-10'
provider_name: Sheeva
provider_slug: sheeva
slug: sheeva-ai-preferences
source_date: '2026-11-10'
source_filename: sheeva-ai-preferences.yml
source_heading: AI Preferences
source_page: https://sheeva.ai/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Sheeva\naid: sheeva\nurl: https://sheeva.ai/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not use any robot, spider or other intelligent agent software or device to access or monitor the\n    Platform in any manner;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://sheeva.ai\n"
source_yaml_url: https://artifacts.apis.io/sheeva/ai-preferences/sheeva-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Sheeva's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Connected Vehicles
- Automotive
- Payments
- Fintech
- In-Vehicle Payments
- EV Charging
- Parking
- Location Intelligence
- Mobility
---
