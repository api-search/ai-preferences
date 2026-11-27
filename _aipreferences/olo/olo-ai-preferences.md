---
api_specs:
- filename: olo-webhooks-asyncapi.yml
  format: yaml
  label: Olo Webhooks
  slug: olo-webhooks
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/olo/asyncapi/olo-webhooks-asyncapi.yml
- filename: olo-accounts-api-openapi.yml
  format: yaml
  label: Olo Accounts API
  slug: olo-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-accounts-api-openapi.yml
- filename: olo-accruals-api-openapi.yml
  format: yaml
  label: Olo Accruals API
  slug: olo-accruals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-accruals-api-openapi.yml
- filename: olo-brand-api-openapi.yml
  format: yaml
  label: Olo Brand API
  slug: olo-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-brand-api-openapi.yml
- filename: olo-promotions-api-openapi.yml
  format: yaml
  label: Olo Promotions API
  slug: olo-promotions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-promotions-api-openapi.yml
- filename: olo-rails-api-openapi.yml
  format: yaml
  label: Olo Rails API
  slug: olo-rails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-rails-api-openapi.yml
- filename: olo-users-api-openapi.yml
  format: yaml
  label: Olo Users API
  slug: olo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/olo/openapi/olo-users-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Your application may make automated calls or other data requests to or through the Olo network (“Calls”). Olo may at any time, and over any given period of time, delay or limit the number of Calls you may send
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
    x-probed: https://www.olo.com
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
name: Olo
provenance_date: '2026-11-10'
provider_name: Olo
provider_slug: olo
slug: olo-ai-preferences
source_date: '2026-11-10'
source_filename: olo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.olo.com/api-usage-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Olo\naid: olo\nurl: https://www.olo.com/api-usage-terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Your application may make automated calls or other data requests to or through the Olo network (“Calls”).\n    Olo may at any time, and over any given period of time, delay or limit the number of Calls you may send\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.olo.com\n"
source_yaml_url: https://artifacts.apis.io/olo/ai-preferences/olo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Olo's own page on 2026-11-10.
synthetic: false
tags:
- Food Service
- Restaurant
- Online Ordering
- Delivery
- Point-of-Sale
- Hospitality
- Payments
- Loyalty
- Marketing
---
