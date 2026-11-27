---
api_specs:
- filename: equals-memories-api-openapi.yml
  format: yaml
  label: Equals Memories API
  slug: equals-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/equals/openapi/equals-memories-api-openapi.yml
claim_count: 1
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://equals.com
  train_ai:
    stance: conditional
    text: a non-exclusive, perpetual, irrevocable, worldwide, royalty-free, fully paid up, sublicenseable (through multiple tiers), transferable right and license to copy, distribute, display and creat e derivative works of and otherwise use the Customer Data for Equals’s business purposes, including without limitation to train and/or improve the Plat form
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Equals
provenance_date: '2026-11-09'
provider_name: Equals
provider_slug: equals
slug: equals-ai-preferences
source_date: '2026-11-09'
source_filename: equals-ai-preferences.yml
source_heading: AI Preferences
source_page: https://equals.com/policies/equals-online-terms-and-conditions-GP-april-11-22.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Equals\naid: equals\nurl: https://equals.com/policies/equals-online-terms-and-conditions-GP-april-11-22.pdf\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: a non-exclusive, perpetual, irrevocable, worldwide, royalty-free, fully paid up, sublicenseable (through\n    multiple tiers), transferable right and license to copy, distribute, display and creat e derivative works of\n    and otherwise use the Customer Data for Equals’s business purposes, including without limitation to train and/or\n    improve the Plat form\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n\
  \  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://equals.com\n"
source_yaml_url: https://artifacts.apis.io/equals/ai-preferences/equals-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Equals's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Analytics
- Spreadsheets
- Business Intelligence
- Dashboards
- Data
- Revenue Operations
- Reporting
- MCP
- A2A
---
