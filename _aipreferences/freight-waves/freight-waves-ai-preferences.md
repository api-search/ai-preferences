---
api_specs:
- filename: freight-waves-authentication-api-openapi.yml
  format: yaml
  label: Freight Waves Authentication API
  slug: freight-waves-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freight-waves/openapi/freight-waves-authentication-api-openapi.yml
- filename: freight-waves-data-api-openapi.yml
  format: yaml
  label: Freight Waves Data API
  slug: freight-waves-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freight-waves/openapi/freight-waves-data-api-openapi.yml
- filename: freight-waves-lookup-api-openapi.yml
  format: yaml
  label: Freight Waves Lookup API
  slug: freight-waves-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freight-waves/openapi/freight-waves-lookup-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider or other automatic device, process or means to access the Web Sites for any purpose, including monitoring or copying any of the material on the Web Sites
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
    x-probed: https://freightwaves.com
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
name: Freight Waves
provenance_date: '2026-11-09'
provider_name: Freight Waves
provider_slug: freight-waves
slug: freight-waves-ai-preferences
source_date: '2026-11-09'
source_filename: freight-waves-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.freightwaves.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Freight Waves\naid: freight-waves\nurl: https://www.freightwaves.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider or other automatic device, process or means to access the Web Sites for any purpose,\n    including monitoring or copying any of the material on the Web Sites\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://freightwaves.com\n"
source_yaml_url: https://artifacts.apis.io/freight-waves/ai-preferences/freight-waves-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Freight Waves's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Freight
- Logistics
- Supply Chain
- Transportation
- Trucking
- Market Data
- Analytics
- Freight Rates
- Sonar
---
