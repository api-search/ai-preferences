---
api_specs:
- filename: leadiq-account-api-openapi.yml
  format: yaml
  label: LeadIQ Account API
  slug: leadiq-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadiq/openapi/leadiq-account-api-openapi.yml
- filename: leadiq-lists-api-openapi.yml
  format: yaml
  label: LeadIQ Lists API
  slug: leadiq-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadiq/openapi/leadiq-lists-api-openapi.yml
- filename: leadiq-prospects-api-openapi.yml
  format: yaml
  label: LeadIQ Prospects API
  slug: leadiq-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadiq/openapi/leadiq-prospects-api-openapi.yml
- filename: leadiq-company-lists-api-openapi.yml
  format: yaml
  label: LeadIQ Company Lists API
  slug: leadiq-company-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadiq/openapi/leadiq-company-lists-api-openapi.yml
- filename: leadiq-salesforce-api-openapi.yml
  format: yaml
  label: LeadIQ Salesforce API
  slug: leadiq-salesforce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadiq/openapi/leadiq-salesforce-api-openapi.yml
- filename: leadiq-graph-ql-api-openapi.yml
  format: yaml
  label: LeadIQ Graph QL API
  slug: leadiq-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadiq/openapi/leadiq-graph-ql-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, crawler, scraper or other automated means or interface not provided by us to access the Services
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
    x-probed: https://leadiq.com
  train_ai:
    stance: conditional
    text: LeadIQ may use Inputs and Outputs to train or otherwise improve the AI Services, but only if such Inputs and Outputs have been (a) de-identified so that they do not identify Customer, its Authorized Users or any other person and (b) aggregated with data across other customers.
  train_genai:
    stance: conditional
    text: '"AI Services" means large language models (LLMs) or other machine learning or artificial intelligence features of the Services. LeadIQ may use Inputs and Outputs to train or otherwise improve the AI Services'
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: LeadIQ
provenance_date: '2026-11-09'
provider_name: LeadIQ
provider_slug: leadiq
slug: leadiq-ai-preferences
source_date: '2026-11-09'
source_filename: leadiq-ai-preferences.yml
source_heading: AI Preferences
source_page: https://leadiq.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LeadIQ\naid: leadiq\nurl: https://leadiq.com/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: LeadIQ may use Inputs and Outputs to train or otherwise improve the AI Services, but only if such Inputs\n    and Outputs have been (a) de-identified so that they do not identify Customer, its Authorized Users or any other\n    person and (b) aggregated with data across other customers.\ntrain_genai:\n  stance: conditional\n  text: '\"AI Services\" means large language models (LLMs) or other machine learning or artificial intelligence features\n    of the Services. LeadIQ may\
  \ use Inputs and Outputs to train or otherwise improve the AI Services'\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, crawler, scraper or other automated means or interface not provided by us to access\n    the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://leadiq.com\n"
source_yaml_url: https://artifacts.apis.io/leadiq/ai-preferences/leadiq-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from LeadIQ's own page on 2026-11-09.
synthetic: false
tags:
- Sales Intelligence
- B2B Data
- Contact Data
- Lead Generation
- Prospecting
- CRM Enrichment
- Sales Engagement
- GraphQL
- MCP
- Revenue Operations
- Go-To-Market
- Data Enrichment
---
