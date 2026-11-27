---
api_specs:
- filename: findigs-applications-api-openapi.yml
  format: yaml
  label: Findigs Applications API
  slug: findigs-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findigs/openapi/findigs-applications-api-openapi.yml
- filename: findigs-groups-api-openapi.yml
  format: yaml
  label: Findigs Groups API
  slug: findigs-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findigs/openapi/findigs-groups-api-openapi.yml
- filename: findigs-listings-api-openapi.yml
  format: yaml
  label: Findigs Listings API
  slug: findigs-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findigs/openapi/findigs-listings-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any bots, worms, deep-links, page or screen scrapes, robots, spiders, automatic or manual devices on the Site or any Services.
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
    llms_txt_url: https://www.findigs.com/llms.txt
    x-probed: https://www.findigs.com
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
name: Findigs
provenance_date: '2026-11-09'
provider_name: Findigs
provider_slug: findigs
slug: findigs-ai-preferences
source_date: '2026-11-09'
source_filename: findigs-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.findigs.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Findigs\naid: findigs\nurl: https://www.findigs.com/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any bots, worms, deep-links, page or screen scrapes, robots, spiders, automatic or manual devices on\n    the Site or any Services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://www.findigs.com/llms.txt\n  x-probed: https://www.findigs.com\n"
source_yaml_url: https://artifacts.apis.io/findigs/ai-preferences/findigs-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Findigs's own page on 2026-11-09.
synthetic: false
tags:
- rental-screening
- Tenant Screening
- Resident Screening
- rental-application
- Underwriting
- Decisioning
- Identity Verification
- Income Verification
- Credit Check
- Background Checks
- Fraud Prevention
- Property Management
- Real Estate
- PropTech
- FCRA
- Fair Housing
- Webhook
---
