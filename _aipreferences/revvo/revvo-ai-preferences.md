---
api_specs:
- filename: revvo-api-keys-api-openapi.yml
  format: yaml
  label: Revvo Api-keys API
  slug: revvo-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revvo/openapi/revvo-api-keys-api-openapi.yml
- filename: revvo-auth-api-openapi.yml
  format: yaml
  label: Revvo Auth API
  slug: revvo-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revvo/openapi/revvo-auth-api-openapi.yml
- filename: revvo-device-api-openapi.yml
  format: yaml
  label: Revvo Device API
  slug: revvo-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revvo/openapi/revvo-device-api-openapi.yml
- filename: revvo-event-api-openapi.yml
  format: yaml
  label: Revvo Event API
  slug: revvo-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revvo/openapi/revvo-event-api-openapi.yml
- filename: revvo-fleet-api-openapi.yml
  format: yaml
  label: Revvo Fleet API
  slug: revvo-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revvo/openapi/revvo-fleet-api-openapi.yml
- filename: revvo-tire-operation-api-openapi.yml
  format: yaml
  label: Revvo Tire Operation API
  slug: revvo-tire-operation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revvo/openapi/revvo-tire-operation-api-openapi.yml
- filename: revvo-vehicle-api-openapi.yml
  format: yaml
  label: Revvo Vehicle API
  slug: revvo-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/revvo/openapi/revvo-vehicle-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (i) to spam, phish, pharm, pretext, spider, crawl, or scrape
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
    x-probed: https://www.revvo.ai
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
name: Revvo
provenance_date: '2026-11-10'
provider_name: Revvo
provider_slug: revvo
slug: revvo-ai-preferences
source_date: '2026-11-10'
source_filename: revvo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.revvo.ai/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Revvo\naid: revvo\nurl: https://www.revvo.ai/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (i) to spam, phish, pharm, pretext, spider, crawl, or scrape\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.revvo.ai\n"
source_yaml_url: https://artifacts.apis.io/revvo/ai-preferences/revvo-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Revvo's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fleet Management
- Transportation
- Tire Management
- TPMS
- Telematics
- IoT
- Logistics
---
