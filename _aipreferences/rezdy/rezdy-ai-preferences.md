---
api_specs:
- filename: rezdy-availability-api-openapi.yml
  format: yaml
  label: Rezdy Availability API
  slug: rezdy-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-availability-api-openapi.yml
- filename: rezdy-bookings-api-openapi.yml
  format: yaml
  label: Rezdy Bookings API
  slug: rezdy-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-bookings-api-openapi.yml
- filename: rezdy-categories-api-openapi.yml
  format: yaml
  label: Rezdy Categories API
  slug: rezdy-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-categories-api-openapi.yml
- filename: rezdy-companies-api-openapi.yml
  format: yaml
  label: Rezdy Companies API
  slug: rezdy-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-companies-api-openapi.yml
- filename: rezdy-manifest-api-openapi.yml
  format: yaml
  label: Rezdy Manifest API
  slug: rezdy-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-manifest-api-openapi.yml
- filename: rezdy-products-api-openapi.yml
  format: yaml
  label: Rezdy Products API
  slug: rezdy-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-products-api-openapi.yml
- filename: rezdy-resources-api-openapi.yml
  format: yaml
  label: Rezdy Resources API
  slug: rezdy-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-resources-api-openapi.yml
- filename: rezdy-vouchers-api-openapi.yml
  format: yaml
  label: Rezdy Vouchers API
  slug: rezdy-vouchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-vouchers-api-openapi.yml
- filename: rezdy-supplier-api-openapi.yml
  format: yaml
  label: Rezdy Supplier API
  slug: rezdy-supplier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-supplier-api-openapi.yml
- filename: rezdy-agent-api-openapi.yml
  format: yaml
  label: Rezdy Agent API
  slug: rezdy-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-agent-api-openapi.yml
- filename: rezdy-rezdyconnect-api-openapi.yml
  format: yaml
  label: RezdyConnect
  slug: rezdyconnect
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-rezdyconnect-api-openapi.yml
- filename: rezdy-webhooks-api-openapi.yml
  format: yaml
  label: Rezdy Webhooks
  slug: rezdy-webhooks
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rezdy/openapi/rezdy-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: obtain or attempt to obtain any materials or information through any means not intentionally made available or provided for by the Website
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
    llms_txt_url: https://rezdy.com/llms.txt
    x-probed: https://rezdy.com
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
name: Rezdy
provenance_date: '2026-11-10'
provider_name: Rezdy
provider_slug: rezdy
slug: rezdy-ai-preferences
source_date: '2026-11-10'
source_filename: rezdy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://rezdy.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rezdy\naid: rezdy\nurl: https://rezdy.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: obtain or attempt to obtain any materials or information through any means not intentionally made available\n    or provided for by the Website\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://rezdy.com/llms.txt\n\
  \  x-probed: https://rezdy.com\n"
source_yaml_url: https://artifacts.apis.io/rezdy/ai-preferences/rezdy-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Rezdy's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Travel
- Booking
- Software-as-a-Service
- Tourism
---
