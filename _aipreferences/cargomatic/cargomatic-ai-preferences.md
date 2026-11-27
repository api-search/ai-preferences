---
api_specs:
- filename: cargomatic-authorization-api-openapi.yml
  format: yaml
  label: Cargomatic Authorization API
  slug: cargomatic-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargomatic/openapi/cargomatic-authorization-api-openapi.yml
- filename: cargomatic-carrier-api-openapi.yml
  format: yaml
  label: Cargomatic Carrier API
  slug: cargomatic-carrier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargomatic/openapi/cargomatic-carrier-api-openapi.yml
- filename: cargomatic-document-api-openapi.yml
  format: yaml
  label: Cargomatic Document API
  slug: cargomatic-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargomatic/openapi/cargomatic-document-api-openapi.yml
- filename: cargomatic-shipper-api-openapi.yml
  format: yaml
  label: Cargomatic Shipper API
  slug: cargomatic-shipper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargomatic/openapi/cargomatic-shipper-api-openapi.yml
- filename: cargomatic-stops-api-openapi.yml
  format: yaml
  label: Cargomatic Stops API
  slug: cargomatic-stops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cargomatic/openapi/cargomatic-stops-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: introduce software or automated Agents or scripts to the Service so as to produce multiple accounts, generate automated searches, requests and queries, or to strip, scrape, or mine data from the Service.
  agent_onboarding:
    stance: prohibited
    text: introduce software or automated Agents or scripts to the Service so as to produce multiple accounts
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
    llms_txt_url: https://cargomatic.com/llms.txt
    x-probed: https://cargomatic.com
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
name: Cargomatic
provenance_date: '2026-11-09'
provider_name: Cargomatic
provider_slug: cargomatic
slug: cargomatic-ai-preferences
source_date: '2026-11-09'
source_filename: cargomatic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cargomatic.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cargomatic\naid: cargomatic\nurl: https://cargomatic.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: introduce software or automated Agents or scripts to the Service so as to produce multiple accounts\nagent_actions:\n  stance: prohibited\n  text: introduce software or automated Agents or scripts to the Service so as to produce multiple accounts, generate\n    automated searches, requests and queries, or\
  \ to strip, scrape, or mine data from the Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://cargomatic.com/llms.txt\n  x-probed: https://cargomatic.com\n"
source_yaml_url: https://artifacts.apis.io/cargomatic/ai-preferences/cargomatic-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Cargomatic's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Logistics
- Freight
- Drayage
- Transportation
- Supply Chain
- Shipping
- Trucking
- Marketplace
- Intermodal
---
