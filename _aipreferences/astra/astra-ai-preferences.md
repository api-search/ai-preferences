---
api_specs:
- filename: astra-accounts-api-openapi.yml
  format: yaml
  label: Astra Accounts API
  slug: astra-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-accounts-api-openapi.yml
- filename: astra-authorization-api-openapi.yml
  format: yaml
  label: Astra Authorization API
  slug: astra-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-authorization-api-openapi.yml
- filename: astra-cards-api-openapi.yml
  format: yaml
  label: Astra Cards API
  slug: astra-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-cards-api-openapi.yml
- filename: astra-instant-payment-eligibility-api-openapi.yml
  format: yaml
  label: Astra Instant Payment Eligibility API
  slug: astra-instant-payment-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-instant-payment-eligibility-api-openapi.yml
- filename: astra-payment-instruments-api-openapi.yml
  format: yaml
  label: Astra Payment Instruments API
  slug: astra-payment-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-payment-instruments-api-openapi.yml
- filename: astra-routines-api-openapi.yml
  format: yaml
  label: Astra Routines API
  slug: astra-routines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-routines-api-openapi.yml
- filename: astra-transfers-api-openapi.yml
  format: yaml
  label: Astra Transfers API
  slug: astra-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-transfers-api-openapi.yml
- filename: astra-user-api-openapi.yml
  format: yaml
  label: Astra User API
  slug: astra-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astra/openapi/astra-user-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (a) use any robot, spider, scraper, or other automatic or manual device, process, or means to access the Site, the Services, or copy any Astra Content, except as expressly authorized by us;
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
    llms_txt_url: https://astrafi.com/llms.txt
    x-probed: https://astra.finance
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
name: Astra
provenance_date: '2026-11-09'
provider_name: Astra
provider_slug: astra
slug: astra-ai-preferences
source_date: '2026-11-09'
source_filename: astra-ai-preferences.yml
source_heading: AI Preferences
source_page: https://astrafi.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Astra\naid: astra\nurl: https://astrafi.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (a) use any robot, spider, scraper, or other automatic or manual device, process, or means to access the\n    Site, the Services, or copy any Astra Content, except as expressly authorized by us;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://astrafi.com/llms.txt\n  x-probed: https://astra.finance\n"
source_yaml_url: https://artifacts.apis.io/astra/ai-preferences/astra-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Astra's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Payments
- Fintech
- Money Movement
- ACH
- Instant Payments
- Bank Transfers
- Disbursements
---
