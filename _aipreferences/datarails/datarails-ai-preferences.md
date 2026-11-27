---
api_specs:
- filename: datarails-health-api-openapi.yml
  format: yaml
  label: Datarails Health API
  slug: datarails-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarails/openapi/datarails-health-api-openapi.yml
- filename: datarails-ready-api-openapi.yml
  format: yaml
  label: Datarails Ready API
  slug: datarails-ready-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarails/openapi/datarails-ready-api-openapi.yml
- filename: datarails-well-known-api-openapi.yml
  format: yaml
  label: Datarails .well Known API
  slug: datarails-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarails/openapi/datarails-well-known-api-openapi.yml
- filename: datarails-oauth-api-openapi.yml
  format: yaml
  label: Datarails OAUTH API
  slug: datarails-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarails/openapi/datarails-oauth-api-openapi.yml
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
    llms_txt_url: https://www.datarails.com/llms.txt
    x-probed: https://www.datarails.com
  train_ai:
    stance: conditional
    text: Unless explicitly stated otherwise, AI Content is not used to train general-purpose AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Datarails
provenance_date: '2026-11-09'
provider_name: Datarails
provider_slug: datarails
slug: datarails-ai-preferences
source_date: '2026-11-09'
source_filename: datarails-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.datarails.com/datarails-ai-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Datarails\naid: datarails\nurl: https://www.datarails.com/datarails-ai-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Unless explicitly stated otherwise, AI Content is not used to train general-purpose AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.datarails.com/llms.txt\n\
  \  x-probed: https://www.datarails.com\n"
source_yaml_url: https://artifacts.apis.io/datarails/ai-preferences/datarails-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Datarails's own page on 2026-11-09.
synthetic: false
tags:
- Company
- FP&A
- Financial Planning
- Finance
- Accounting
- Budgeting
- Forecasting
- Business Intelligence
- Reporting
- Data Integration
- MCP
- Artificial Intelligence
- Excel
- Software-as-a-Service
---
