---
api_specs:
- filename: titus-authorizations-api-openapi.yml
  format: yaml
  label: Titus Authorizations API
  slug: titus-authorizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/titus/openapi/titus-authorizations-api-openapi.yml
- filename: titus-businessconnections-api-openapi.yml
  format: yaml
  label: Titus Business Connections API
  slug: titus-businessconnections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/titus/openapi/titus-businessconnections-api-openapi.yml
- filename: titus-checkouts-api-openapi.yml
  format: yaml
  label: Titus Checkouts API
  slug: titus-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/titus/openapi/titus-checkouts-api-openapi.yml
- filename: titus-customers-api-openapi.yml
  format: yaml
  label: Titus Customers API
  slug: titus-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/titus/openapi/titus-customers-api-openapi.yml
- filename: titus-listings-api-openapi.yml
  format: yaml
  label: Titus Listings API
  slug: titus-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/titus/openapi/titus-listings-api-openapi.yml
- filename: titus-platformpayouts-api-openapi.yml
  format: yaml
  label: Titus Platform Payouts API
  slug: titus-platformpayouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/titus/openapi/titus-platformpayouts-api-openapi.yml
- filename: titus-refunds-api-openapi.yml
  format: yaml
  label: Titus Refunds API
  slug: titus-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/titus/openapi/titus-refunds-api-openapi.yml
- filename: titus-titus-api-api-openapi.yml
  format: yaml
  label: Titus Titus API
  slug: titus-titus-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/titus/openapi/titus-titus-api-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use spiders, crawlers, robots, scrapers, automated tools or any other similar means to access the Services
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://www.gotitus.com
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
name: Titus
provenance_date: '2026-11-10'
provider_name: Titus
provider_slug: titus
slug: titus-ai-preferences
source_date: '2026-11-10'
source_filename: titus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.gotitus.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Titus\naid: titus\nurl: https://www.gotitus.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use spiders, crawlers, robots, scrapers, automated tools or any other similar means to access the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.gotitus.com\n"
source_yaml_url: https://artifacts.apis.io/titus/ai-preferences/titus-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Titus's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Payments
- Fintech
- Orchestration
- B2B
---
