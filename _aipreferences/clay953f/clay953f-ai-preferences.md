---
api_specs:
- filename: clay953f-credits-api-openapi.yml
  format: yaml
  label: Clay953f Credits API
  slug: clay953f-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay953f/openapi/clay953f-credits-api-openapi.yml
- filename: clay953f-me-api-openapi.yml
  format: yaml
  label: Clay953f Me API
  slug: clay953f-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay953f/openapi/clay953f-me-api-openapi.yml
- filename: clay953f-routines-api-openapi.yml
  format: yaml
  label: Clay953f Routines API
  slug: clay953f-routines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay953f/openapi/clay953f-routines-api-openapi.yml
- filename: clay953f-search-api-openapi.yml
  format: yaml
  label: Clay953f Search API
  slug: clay953f-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay953f/openapi/clay953f-search-api-openapi.yml
- filename: clay953f-tables-api-openapi.yml
  format: yaml
  label: Clay953f Tables API
  slug: clay953f-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay953f/openapi/clay953f-tables-api-openapi.yml
- filename: clay953f-workflowsruns-api-openapi.yml
  format: yaml
  label: Clay953f Workflows Runs API
  slug: clay953f-workflowsruns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clay953f/openapi/clay953f-workflowsruns-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Customer is responsible for its Inputs and for monitoring and reviewing Outputs and Agent Actions taken at its direction.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Customer may submit Customer Data (including in the form of prompts or queries) to the AI Features
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.clay.com
  train_ai:
    stance: conditional
    text: Clay will not use Customer Data, including Inputs and Outputs, to train or fine-tune any AI model without the prior express approval of Customer
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Clay953f
provenance_date: '2026-11-09'
provider_name: Clay953f
provider_slug: clay953f
slug: clay953f-ai-preferences
source_date: '2026-11-09'
source_filename: clay953f-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.clay.com/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Clay953f\naid: clay953f\nurl: https://www.clay.com/legal/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Clay will not use Customer Data, including Inputs and Outputs, to train or fine-tune any AI model without\n    the prior express approval of Customer\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customer may submit Customer Data (including in the form of prompts or queries) to the AI Features\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Customer is responsible for its Inputs\
  \ and for monitoring and reviewing Outputs and Agent Actions taken\n    at its direction.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.clay.com\n"
source_yaml_url: https://artifacts.apis.io/clay953f/ai-preferences/clay953f-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Clay953f's own page on 2026-11-09.
synthetic: false
tags:
- Data Marketplace
- CRM Enrichment
- AI Agents
---
