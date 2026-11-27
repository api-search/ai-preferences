---
api_specs:
- filename: snaplogic-asset-management-api-openapi.yml
  format: yaml
  label: SnapLogic Asset Management API
  slug: snaplogic-asset-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplogic/openapi/snaplogic-asset-management-api-openapi.yml
- filename: snaplogic-runtime-api-openapi.yml
  format: yaml
  label: SnapLogic Runtime API
  slug: snaplogic-runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplogic/openapi/snaplogic-runtime-api-openapi.yml
- filename: snaplogic-tasks-api-openapi.yml
  format: yaml
  label: SnapLogic Tasks API
  slug: snaplogic-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplogic/openapi/snaplogic-tasks-api-openapi.yml
- filename: snaplogic-users-and-groups-api-openapi.yml
  format: yaml
  label: SnapLogic Users and Groups API
  slug: snaplogic-users-and-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snaplogic/openapi/snaplogic-users-and-groups-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use manual or automated software, devices, or other processes to “crawl” or “spider” any page of the Site.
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
    content_signals: true
    llms_txt_url: https://www.snaplogic.com/llms.txt
    x-probed: https://www.snaplogic.com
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
name: SnapLogic
provenance_date: '2026-11-10'
provider_name: SnapLogic
provider_slug: snaplogic
slug: snaplogic-ai-preferences
source_date: '2026-11-10'
source_filename: snaplogic-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.snaplogic.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SnapLogic\naid: snaplogic\nurl: https://www.snaplogic.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use manual or automated software, devices, or other processes to “crawl” or “spider” any page of the Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.snaplogic.com/llms.txt\n\
  \  x-probed: https://www.snaplogic.com\n"
source_yaml_url: https://artifacts.apis.io/snaplogic/ai-preferences/snaplogic-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from SnapLogic's own page on 2026-11-10.
synthetic: false
tags:
- Artificial Intelligence
- API Management
- Automation
- Data Integration
- Integration
- iPaaS
- Management
---
