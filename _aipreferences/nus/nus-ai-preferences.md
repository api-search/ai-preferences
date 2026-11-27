---
api_specs:
- filename: nus-authorization-api-openapi.yml
  format: yaml
  label: National University of Singapore Authorization API
  slug: nus-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nus/openapi/nus-authorization-api-openapi.yml
- filename: nus-discovery-api-openapi.yml
  format: yaml
  label: National University of Singapore Discovery API
  slug: nus-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nus/openapi/nus-discovery-api-openapi.yml
- filename: nus-session-api-openapi.yml
  format: yaml
  label: National University of Singapore Session API
  slug: nus-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nus/openapi/nus-session-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: Conducting text and data mining without prior approval from National University of Singapore Libraries (NUS Libraries) , including the use of artificial intelligence tools, are prohibited.
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://nus.edu.sg
  train_ai:
    stance: prohibited
    text: Conducting text and data mining without prior approval from National University of Singapore Libraries (NUS Libraries) , including the use of artificial intelligence tools, are prohibited.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: National University of Singapore
provenance_date: '2026-11-10'
provider_name: National University of Singapore
provider_slug: nus
slug: nus-ai-preferences
source_date: '2026-11-10'
source_filename: nus-ai-preferences.yml
source_heading: AI Preferences
source_page: https://libguides.nus.edu.sg/new2nus/acadintegrity
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: National University of Singapore\naid: nus\nurl: https://libguides.nus.edu.sg/new2nus/acadintegrity\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Conducting text and data mining without prior approval from National University of Singapore Libraries (NUS\n    Libraries) , including the use of artificial intelligence tools, are prohibited.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: Conducting text and data mining without prior approval from National University of Singapore Libraries (NUS\n    Libraries) , including the use of artificial intelligence\
  \ tools, are prohibited.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://nus.edu.sg\n"
source_yaml_url: https://artifacts.apis.io/nus/ai-preferences/nus-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from National University of Singapore's own page on 2026-11-10.
synthetic: false
tags:
- University
- Higher Education
- Education
- Singapore
- Research
- Identity Federation
- Research Repository
- Course Catalog
- Open Access
- LMS
---
