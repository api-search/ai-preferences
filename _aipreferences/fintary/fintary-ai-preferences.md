---
api_specs:
- filename: fintary-agents-api-openapi.yml
  format: yaml
  label: Fintary Agents API
  slug: fintary-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-agents-api-openapi.yml
- filename: fintary-ams-agents-api-openapi.yml
  format: yaml
  label: Fintary AMS - Agents API
  slug: fintary-ams-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-ams-agents-api-openapi.yml
- filename: fintary-ams-configs-api-openapi.yml
  format: yaml
  label: Fintary AMS - Configs API
  slug: fintary-ams-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-ams-configs-api-openapi.yml
- filename: fintary-ams-customers-api-openapi.yml
  format: yaml
  label: Fintary AMS - Customers API
  slug: fintary-ams-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-ams-customers-api-openapi.yml
- filename: fintary-ams-policies-api-openapi.yml
  format: yaml
  label: Fintary AMS - Policies API
  slug: fintary-ams-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-ams-policies-api-openapi.yml
- filename: fintary-ams-registry-api-openapi.yml
  format: yaml
  label: Fintary AMS - Registry API
  slug: fintary-ams-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-ams-registry-api-openapi.yml
- filename: fintary-ams-tasks-api-openapi.yml
  format: yaml
  label: Fintary AMS - Tasks API
  slug: fintary-ams-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-ams-tasks-api-openapi.yml
- filename: fintary-analytics-api-openapi.yml
  format: yaml
  label: Fintary Analytics API
  slug: fintary-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-analytics-api-openapi.yml
- filename: fintary-commission-reports-api-openapi.yml
  format: yaml
  label: Fintary Commission Reports API
  slug: fintary-commission-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-commission-reports-api-openapi.yml
- filename: fintary-documents-api-openapi.yml
  format: yaml
  label: Fintary Documents API
  slug: fintary-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintary/openapi/fintary-documents-api-openapi.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://fintary.com
  train_ai:
    stance: allowed
    text: training, validating, testing, and improving machine learning models, including large language models and recommendation algorithms
  train_genai:
    stance: allowed
    text: training, validating, testing, and improving machine learning models, including large language models and recommendation algorithms
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Fintary
provenance_date: '2026-11-09'
provider_name: Fintary
provider_slug: fintary
slug: fintary-ai-preferences
source_date: '2026-11-09'
source_filename: fintary-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.fintary.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fintary\naid: fintary\nurl: https://www.fintary.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: training, validating, testing, and improving machine learning models, including large language models and\n    recommendation algorithms\ntrain_genai:\n  stance: allowed\n  text: training, validating, testing, and improving machine learning models, including large language models and\n    recommendation algorithms\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://fintary.com\n"
source_yaml_url: https://artifacts.apis.io/fintary/ai-preferences/fintary-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Fintary's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Insurance
- Insurtech
- Commissions
- Revenue Operations
- Analytics
- Agency Management
- Policy Management
- Payouts
- Reconciliation
- OpenAPI
---
