---
api_specs:
- filename: tradera-auth-api-openapi.yml
  format: yaml
  label: Tradera Auth API
  slug: tradera-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-auth-api-openapi.yml
- filename: tradera-buyer-api-openapi.yml
  format: yaml
  label: Tradera Buyer API
  slug: tradera-buyer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-buyer-api-openapi.yml
- filename: tradera-categories-api-openapi.yml
  format: yaml
  label: Tradera Categories API
  slug: tradera-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-categories-api-openapi.yml
- filename: tradera-items-api-openapi.yml
  format: yaml
  label: Tradera Items API
  slug: tradera-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-items-api-openapi.yml
- filename: tradera-listings-api-openapi.yml
  format: yaml
  label: Tradera Listings API
  slug: tradera-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-listings-api-openapi.yml
- filename: tradera-orders-api-openapi.yml
  format: yaml
  label: Tradera Orders API
  slug: tradera-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-orders-api-openapi.yml
- filename: tradera-program-api-openapi.yml
  format: yaml
  label: Tradera Program API
  slug: tradera-program-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-program-api-openapi.yml
- filename: tradera-reference-data-api-openapi.yml
  format: yaml
  label: Tradera Reference Data API
  slug: tradera-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-reference-data-api-openapi.yml
- filename: tradera-search-api-openapi.yml
  format: yaml
  label: Tradera Search API
  slug: tradera-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-search-api-openapi.yml
- filename: tradera-tradera-api-services-core-api-openapi.yml
  format: yaml
  label: Tradera Tradera.Api.Services.Core API
  slug: tradera-tradera-api-services-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-tradera-api-services-core-api-openapi.yml
- filename: tradera-users-api-openapi.yml
  format: yaml
  label: Tradera Users API
  slug: tradera-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradera/openapi/tradera-users-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: använda automatiserade metoder såsom skrapning, robotar eller liknande utan Traderas skriftliga tillstånd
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
    x-probed: https://tradera.com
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
name: Tradera
provenance_date: '2026-11-10'
provider_name: Tradera
provider_slug: tradera
slug: tradera-ai-preferences
source_date: '2026-11-10'
source_filename: tradera-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.tradera.com/support/se/terms/terms-and-conditions/anvaendaravtal-2026-04-15/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tradera\naid: tradera\nurl: https://www.tradera.com/support/se/terms/terms-and-conditions/anvaendaravtal-2026-04-15/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: använda automatiserade metoder såsom skrapning, robotar eller liknande utan Traderas skriftliga tillstånd\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://tradera.com\n"
source_yaml_url: https://artifacts.apis.io/tradera/ai-preferences/tradera-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Tradera's own page on 2026-11-10.
synthetic: false
tags:
- Marketplace
- E-Commerce
- Secondhand
- Auctions
- Sweden
---
