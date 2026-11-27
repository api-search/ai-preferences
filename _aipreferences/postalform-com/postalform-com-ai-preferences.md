---
api_specs:
- filename: postalform-com-api-keys-api-openapi.yml
  format: yaml
  label: PostalForm Api Keys API
  slug: postalform-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-api-keys-api-openapi.yml
- filename: postalform-com-credits-api-openapi.yml
  format: yaml
  label: PostalForm Credits API
  slug: postalform-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-credits-api-openapi.yml
- filename: postalform-com-documents-api-openapi.yml
  format: yaml
  label: PostalForm Documents API
  slug: postalform-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-documents-api-openapi.yml
- filename: postalform-com-letters-api-openapi.yml
  format: yaml
  label: PostalForm Letters API
  slug: postalform-com-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-letters-api-openapi.yml
- filename: postalform-com-machine-api-openapi.yml
  format: yaml
  label: PostalForm Machine API
  slug: postalform-com-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-machine-api-openapi.yml
- filename: postalform-com-postcards-api-openapi.yml
  format: yaml
  label: PostalForm Postcards API
  slug: postalform-com-postcards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-postcards-api-openapi.yml
- filename: postalform-com-return-receipts-api-openapi.yml
  format: yaml
  label: PostalForm Return Receipts API
  slug: postalform-com-return-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-return-receipts-api-openapi.yml
- filename: postalform-com-webhook-endpoints-api-openapi.yml
  format: yaml
  label: PostalForm Webhook Endpoints API
  slug: postalform-com-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-webhook-endpoints-api-openapi.yml
- filename: postalform-com-webhook-events-api-openapi.yml
  format: yaml
  label: PostalForm Webhook Events API
  slug: postalform-com-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postalform-com/openapi/postalform-com-webhook-events-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Agent workflows that submit orders without proper user authorization, spend controls, or review; evade payment challenges; falsify request data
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
    llms_txt_url: https://postalform.com/llms.txt
    x-probed: https://postalform.com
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
name: PostalForm
provenance_date: '2026-11-10'
provider_name: PostalForm
provider_slug: postalform-com
slug: postalform-com-ai-preferences
source_date: '2026-11-10'
source_filename: postalform-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://postalform.com/acceptable-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PostalForm\naid: postalform-com\nurl: https://postalform.com/acceptable-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Agent workflows that submit orders without proper user authorization, spend controls, or review; evade payment\n    challenges; falsify request data\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://postalform.com/llms.txt\n  x-probed: https://postalform.com\n"
source_yaml_url: https://artifacts.apis.io/postalform-com/ai-preferences/postalform-com-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from PostalForm's own page on 2026-11-10.
synthetic: false
tags:
- Physical Mail
- Print & Mail
- Postal Mail
- Certified Mail
- Documents
- Agents
- Agentic Commerce
- MCP
- A2A
- x402
- Machine Payments
- Webhook
- Agent-Native
- United States
---
