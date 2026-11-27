---
api_specs:
- filename: badger-maps-accounts-api-openapi.yml
  format: yaml
  label: Badger Maps Accounts API
  slug: badger-maps-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/badger-maps/openapi/badger-maps-accounts-api-openapi.yml
- filename: badger-maps-check-ins-api-openapi.yml
  format: yaml
  label: Badger Maps Check-Ins API
  slug: badger-maps-check-ins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/badger-maps/openapi/badger-maps-check-ins-api-openapi.yml
- filename: badger-maps-locations-api-openapi.yml
  format: yaml
  label: Badger Maps Locations API
  slug: badger-maps-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/badger-maps/openapi/badger-maps-locations-api-openapi.yml
- filename: badger-maps-routes-api-openapi.yml
  format: yaml
  label: Badger Maps Routes API
  slug: badger-maps-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/badger-maps/openapi/badger-maps-routes-api-openapi.yml
- filename: badger-maps-users-api-openapi.yml
  format: yaml
  label: Badger Maps Users API
  slug: badger-maps-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/badger-maps/openapi/badger-maps-users-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Your use of any AI-assisted, agentic, or programmatic access method made available through the Services — including access via the MCP server and the AI Features — is subject to the same restrictions, permissions, and obligations applicable to standard use of the Services.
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
    x-probed: https://www.badgermapping.com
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
name: Badger Maps
provenance_date: '2026-11-09'
provider_name: Badger Maps
provider_slug: badger-maps
slug: badger-maps-ai-preferences
source_date: '2026-11-09'
source_filename: badger-maps-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.badgermapping.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Badger Maps\naid: badger-maps\nurl: https://www.badgermapping.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Your use of any AI-assisted, agentic, or programmatic access method made available through the Services\n    — including access via the MCP server and the AI Features — is subject to the same restrictions, permissions,\n    and obligations applicable\
  \ to standard use of the Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.badgermapping.com\n"
source_yaml_url: https://artifacts.apis.io/badger-maps/ai-preferences/badger-maps-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Badger Maps's own page on 2026-11-09.
synthetic: false
tags:
- Field Sales
- Route Planning
- Mapping
- CRM
- Sales Enablement
- Territory Management
---
