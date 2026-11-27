---
api_specs:
- filename: openapi.json
  format: json
  label: Oracle Planning REST API
  slug: oracle-planning-rest-api
  spec_type: OpenAPI
  url: https://docs.oracle.com/en/cloud/saas/planning-budgeting-cloud/rest/openapi.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to use any robot, spider, scraper or other automated means to access the Site or any Oracle accounts, computer systems or networks without Oracle’s express written permission.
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
    x-probed: https://www.oracle.com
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
name: Oracle Planning
provenance_date: '2026-11-10'
provider_name: Oracle Planning
provider_slug: oracle-planning
slug: oracle-planning-ai-preferences
source_date: '2026-11-10'
source_filename: oracle-planning-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.oracle.com/legal/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Oracle Planning\naid: oracle-planning\nurl: https://www.oracle.com/legal/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to use any robot, spider, scraper or other automated means to access the Site or any Oracle\n    accounts, computer systems or networks without Oracle’s express written permission.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.oracle.com\n"
source_yaml_url: https://artifacts.apis.io/oracle-planning/ai-preferences/oracle-planning-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Oracle Planning's own page on 2026-11-10.
synthetic: false
tags:
- Budgeting
- Cloud
- Consolidation
- Enterprise
- EPM
- Financial Close
- Financial Planning
- Forecasting
- Oracle
- Planning
---
