---
api_specs:
- filename: golden-entity-api-api-openapi.yml
  format: yaml
  label: Golden Entity API
  slug: golden-entity-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golden/openapi/golden-entity-api-api-openapi.yml
- filename: golden-query-api-api-openapi.yml
  format: yaml
  label: Golden Query API
  slug: golden-query-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golden/openapi/golden-query-api-api-openapi.yml
- filename: golden-schema-api-api-openapi.yml
  format: yaml
  label: Golden Schema API
  slug: golden-schema-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golden/openapi/golden-schema-api-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may not use any robot, spider or other automatic device, process or means to access our Service for any purpose, including monitoring or copying any of the material on our Service, unless you have an explicit authorization from us.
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
    x-probed: https://www.golden.com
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
name: Golden
provenance_date: '2026-11-09'
provider_name: Golden
provider_slug: golden
slug: golden-ai-preferences
source_date: '2026-11-09'
source_filename: golden-ai-preferences.yml
source_heading: AI Preferences
source_page: https://golden.com/about/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Golden\naid: golden\nurl: https://golden.com/about/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You may not use any robot, spider or other automatic device, process or means to access our Service for\n    any purpose, including monitoring or copying any of the material on our Service, unless you have an explicit\n    authorization from us.\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.golden.com\n"
source_yaml_url: https://artifacts.apis.io/golden/ai-preferences/golden-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Golden's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Knowledge Graph
- Company Data
- Data
- Entities
- Artificial Intelligence
- Search
- Business Intelligence
---
