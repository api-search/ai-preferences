---
api_specs:
- filename: capitalist-capitalist-payments-api-api-openapi.yml
  format: yaml
  label: Capitalist Payments API (v1, deprecated)
  slug: capitalist-capitalist-payments-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capitalist/openapi/capitalist-capitalist-payments-api-api-openapi.yml
- filename: capitalist-account-api-openapi.yml
  format: yaml
  label: Capitalist Account API
  slug: capitalist-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capitalist/openapi/capitalist-account-api-openapi.yml
- filename: capitalist-exchange-api-openapi.yml
  format: yaml
  label: Capitalist Exchange API
  slug: capitalist-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capitalist/openapi/capitalist-exchange-api-openapi.yml
- filename: capitalist-payment-api-openapi.yml
  format: yaml
  label: Capitalist Payment API
  slug: capitalist-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capitalist/openapi/capitalist-payment-api-openapi.yml
- filename: capitalist-rate-api-openapi.yml
  format: yaml
  label: Capitalist Rate API
  slug: capitalist-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/capitalist/openapi/capitalist-rate-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: The Client shall not be entitled to use any means of automated access to the System unless otherwise is agreed on with the Owner of the System.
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
    x-probed: https://capitalist.net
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
name: Capitalist
provenance_date: '2026-11-09'
provider_name: Capitalist
provider_slug: capitalist
slug: capitalist-ai-preferences
source_date: '2026-11-09'
source_filename: capitalist-ai-preferences.yml
source_heading: AI Preferences
source_page: https://capitalist.net/useragreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Capitalist\naid: capitalist\nurl: https://capitalist.net/useragreement\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: The Client shall not be entitled to use any means of automated access to the System unless otherwise is\n    agreed on with the Owner of the System.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://capitalist.net\n"
source_yaml_url: https://artifacts.apis.io/capitalist/ai-preferences/capitalist-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Capitalist's own page on 2026-11-09.
synthetic: false
tags:
- Bulk Payouts
- Cryptocurrency
- Finance
- Mass Payments
- Payment Platform
- Payments
- Payouts
- Remittances
---
