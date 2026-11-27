---
api_specs:
- filename: als-global-preference-api-openapi.yml
  format: yaml
  label: ALS Preference API
  slug: als-global-preference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/als-global/openapi/als-global-preference-api-openapi.yml
- filename: als-global-sample-api-openapi.yml
  format: yaml
  label: ALS Sample API
  slug: als-global-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/als-global/openapi/als-global-sample-api-openapi.yml
- filename: als-global-search-api-openapi.yml
  format: yaml
  label: ALS Search API
  slug: als-global-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/als-global/openapi/als-global-search-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider or other automatic device, process or means to access the Site for any purpose, including monitoring or copying any of the material on the Site;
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
    llms_txt_url: https://www.alsglobal.com/llms.txt
    x-probed: https://www.alsglobal.com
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
name: ALS
provenance_date: '2026-11-09'
provider_name: ALS
provider_slug: als-global
slug: als-global-ai-preferences
source_date: '2026-11-09'
source_filename: als-global-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.alsglobal.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ALS\naid: als-global\nurl: https://www.alsglobal.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider or other automatic device, process or means to access the Site for any purpose, including\n    monitoring or copying any of the material on the Site;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.alsglobal.com/llms.txt\n  x-probed: https://www.alsglobal.com\n"
source_yaml_url: https://artifacts.apis.io/als-global/ai-preferences/als-global-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from ALS's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Laboratory Testing
- Environmental Testing
- Inspection
- Certification
- Geochemistry
- Food Testing
- LIMS Integration
---
