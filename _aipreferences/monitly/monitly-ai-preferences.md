---
api_specs:
- filename: monitly-charts-api-openapi.yml
  format: yaml
  label: Monitly Charts API
  slug: monitly-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monitly/openapi/monitly-charts-api-openapi.yml
- filename: monitly-datasets-api-openapi.yml
  format: yaml
  label: Monitly Datasets API
  slug: monitly-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monitly/openapi/monitly-datasets-api-openapi.yml
- filename: monitly-mcp-api-openapi.yml
  format: yaml
  label: Monitly MCP API
  slug: monitly-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/monitly/openapi/monitly-mcp-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated systems to access the service without permission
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
    llms_txt_url: https://monit.ly/llms.txt
    x-probed: https://monit.ly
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
name: Monitly
provenance_date: '2026-11-10'
provider_name: Monitly
provider_slug: monitly
slug: monitly-ai-preferences
source_date: '2026-11-10'
source_filename: monitly-ai-preferences.yml
source_heading: AI Preferences
source_page: https://monit.ly/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Monitly\naid: monitly\nurl: https://monit.ly/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated systems to access the service without permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://monit.ly/llms.txt\n  x-probed: https://monit.ly\n"
source_yaml_url: https://artifacts.apis.io/monitly/ai-preferences/monitly-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Monitly's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data
- Statistics
- Dashboards
---
