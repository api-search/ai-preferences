---
api_specs:
- filename: jeeng-management-api-openapi.yml
  format: yaml
  label: Jeeng Management API
  slug: jeeng-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jeeng/openapi/jeeng-management-api-openapi.yml
- filename: jeeng-reporting-api-openapi.yml
  format: yaml
  label: Jeeng Reporting API
  slug: jeeng-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jeeng/openapi/jeeng-reporting-api-openapi.yml
- filename: jeeng-revenuestripe-onmicrosoft-com-api-openapi.yml
  format: yaml
  label: Jeeng Revenuestripe.onmicrosoft.com API
  slug: jeeng-revenuestripe-onmicrosoft-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jeeng/openapi/jeeng-revenuestripe-onmicrosoft-com-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, site search or retrieval application, or any other manual or automatic device or process to retrieve, index, data-mine, or in any way reproduce or circumvent the navigational structure or presentation of the Services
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
    x-probed: https://jeeng.com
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
name: Jeeng
provenance_date: '2026-11-09'
provider_name: Jeeng
provider_slug: jeeng
slug: jeeng-ai-preferences
source_date: '2026-11-09'
source_filename: jeeng-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.jeeng.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Jeeng\naid: jeeng\nurl: https://www.jeeng.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, site search or retrieval application, or any other manual or automatic device or\n    process to retrieve, index, data-mine, or in any way reproduce or circumvent the navigational structure or presentation\n    of the Services\nagent_purchases:\n  stance: unstated\n\
  \  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://jeeng.com\n"
source_yaml_url: https://artifacts.apis.io/jeeng/ai-preferences/jeeng-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Jeeng's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Advertising
- Publishing
- Email
- Push Notifications
- Monetization
- AdTech
- Newsletters
- Audience Engagement
- Reporting
- Analytics
- OData
- OAuth
- Authentication
---
