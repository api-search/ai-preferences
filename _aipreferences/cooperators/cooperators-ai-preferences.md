---
api_specs:
- filename: cooperators-event-insurance-api-openapi.yml
  format: yaml
  label: The Co-operators Event Insurance API
  slug: cooperators-event-insurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cooperators/openapi/cooperators-event-insurance-api-openapi.yml
- filename: cooperators-tenant-insurance-api-openapi.yml
  format: yaml
  label: The Co-operators Tenant Insurance API
  slug: cooperators-tenant-insurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cooperators/openapi/cooperators-tenant-insurance-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Prohibited uses of the Applications include but are not limited to "screen scraping", "database scraping" and any other activity intended to collect, store, reorganize or manipulate data on the pages produced by, or displayed on the Applications.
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
    x-probed: https://www.cooperators.ca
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
name: The Co-operators
provenance_date: '2026-11-09'
provider_name: The Co-operators
provider_slug: cooperators
slug: cooperators-ai-preferences
source_date: '2026-11-09'
source_filename: cooperators-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cooperators.ca/en/security-privacy/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: The Co-operators\naid: cooperators\nurl: https://www.cooperators.ca/en/security-privacy/legal\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://duuo.ca/terms-of-use/\n  - https://www.cooperators.ca/en/security-privacy/legal\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Prohibited uses of the Applications include but are not limited to \"screen scraping\", \"database scraping\"\n    and any other activity intended to collect,\
  \ store, reorganize or manipulate data on the pages produced by, or\n    displayed on the Applications.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.cooperators.ca\n"
source_yaml_url: https://artifacts.apis.io/cooperators/ai-preferences/cooperators-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from The Co-operators's own page on 2026-11-09.
synthetic: false
tags:
- Insurance
- Canada
- Property and Casualty
- Life Insurance
- Group Benefits
- Embedded Insurance
- Cooperative
- Wealth Management
- Partner API
---
