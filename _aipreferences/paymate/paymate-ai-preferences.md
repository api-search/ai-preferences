---
api_specs:
- filename: paymate-businesses-api-openapi.yml
  format: yaml
  label: PayMate Businesses API
  slug: paymate-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymate/openapi/paymate-businesses-api-openapi.yml
- filename: paymate-cards-api-openapi.yml
  format: yaml
  label: PayMate Cards API
  slug: paymate-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymate/openapi/paymate-cards-api-openapi.yml
- filename: paymate-collections-api-openapi.yml
  format: yaml
  label: PayMate Collections API
  slug: paymate-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymate/openapi/paymate-collections-api-openapi.yml
- filename: paymate-contacts-api-openapi.yml
  format: yaml
  label: PayMate Contacts API
  slug: paymate-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymate/openapi/paymate-contacts-api-openapi.yml
- filename: paymate-payments-api-openapi.yml
  format: yaml
  label: PayMate Payments API
  slug: paymate-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymate/openapi/paymate-payments-api-openapi.yml
- filename: paymate-reference-api-openapi.yml
  format: yaml
  label: PayMate Reference API
  slug: paymate-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paymate/openapi/paymate-reference-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: using the Paymate Services or the Paymate Platform in an automated manner or otherwise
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
    x-probed: https://paymate.in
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
name: PayMate
provenance_date: '2026-11-10'
provider_name: PayMate
provider_slug: paymate
slug: paymate-ai-preferences
source_date: '2026-11-10'
source_filename: paymate-ai-preferences.yml
source_heading: AI Preferences
source_page: https://paymate.in/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PayMate\naid: paymate\nurl: https://paymate.in/terms.html\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: using the Paymate Services or the Paymate Platform in an automated manner or otherwise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://paymate.in\n"
source_yaml_url: https://artifacts.apis.io/paymate/ai-preferences/paymate-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from PayMate's own page on 2026-11-10.
synthetic: false
tags:
- Payments
- B2B Payments
- Accounts Payable
- Accounts Receivable
- Supply Chain Finance
- Invoice Discounting
- Working Capital
- Commercial Cards
- Financial Services
- India
- Fintech
- Company
---
