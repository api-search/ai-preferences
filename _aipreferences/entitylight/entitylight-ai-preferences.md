---
api_specs:
- filename: entitylight-business-searches-api-openapi.yml
  format: yaml
  label: Entitylight Business Searches API
  slug: entitylight-business-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitylight/openapi/entitylight-business-searches-api-openapi.yml
- filename: entitylight-lookups-api-openapi.yml
  format: yaml
  label: Entitylight Lookups API
  slug: entitylight-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitylight/openapi/entitylight-lookups-api-openapi.yml
- filename: entitylight-ofac-screenings-api-openapi.yml
  format: yaml
  label: Entitylight Ofac Screenings API
  slug: entitylight-ofac-screenings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitylight/openapi/entitylight-ofac-screenings-api-openapi.yml
- filename: entitylight-ucc-searches-api-openapi.yml
  format: yaml
  label: Entitylight Ucc Searches API
  slug: entitylight-ucc-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitylight/openapi/entitylight-ucc-searches-api-openapi.yml
- filename: entitylight-usage-api-openapi.yml
  format: yaml
  label: Entitylight Usage API
  slug: entitylight-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitylight/openapi/entitylight-usage-api-openapi.yml
- filename: entitylight-watches-api-openapi.yml
  format: yaml
  label: Entitylight Watches API
  slug: entitylight-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitylight/openapi/entitylight-watches-api-openapi.yml
- filename: entitylight-webhook-api-openapi.yml
  format: yaml
  label: Entitylight Webhook API
  slug: entitylight-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entitylight/openapi/entitylight-webhook-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape, overload or interfere with the service, get around usage limits, or try to access accounts or systems that aren't yours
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
    llms_txt_url: https://entitylight.com/llms.txt
    x-probed: https://entitylight.com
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
name: Entitylight
provenance_date: '2026-11-09'
provider_name: Entitylight
provider_slug: entitylight
slug: entitylight-ai-preferences
source_date: '2026-11-09'
source_filename: entitylight-ai-preferences.yml
source_heading: AI Preferences
source_page: https://entitylight.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Entitylight\naid: entitylight\nurl: https://entitylight.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape, overload or interfere with the service, get around usage limits, or try to access accounts or systems\n    that aren't yours\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://entitylight.com/llms.txt\n\
  \  x-probed: https://entitylight.com\n"
source_yaml_url: https://artifacts.apis.io/entitylight/ai-preferences/entitylight-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Entitylight's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Business
- UCC
- Litigation
- Monitoring
---
