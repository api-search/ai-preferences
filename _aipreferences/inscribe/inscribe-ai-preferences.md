---
api_specs:
- filename: inscribe-bank-accounts-api-openapi.yml
  format: yaml
  label: Inscribe Bank Accounts API
  slug: inscribe-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inscribe/openapi/inscribe-bank-accounts-api-openapi.yml
- filename: inscribe-collect-sessions-api-openapi.yml
  format: yaml
  label: Inscribe Collect Sessions API
  slug: inscribe-collect-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inscribe/openapi/inscribe-collect-sessions-api-openapi.yml
- filename: inscribe-credit-insights-api-openapi.yml
  format: yaml
  label: Inscribe Credit Insights API
  slug: inscribe-credit-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inscribe/openapi/inscribe-credit-insights-api-openapi.yml
- filename: inscribe-customers-api-openapi.yml
  format: yaml
  label: Inscribe Customers API
  slug: inscribe-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inscribe/openapi/inscribe-customers-api-openapi.yml
- filename: inscribe-documents-api-openapi.yml
  format: yaml
  label: Inscribe Documents API
  slug: inscribe-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inscribe/openapi/inscribe-documents-api-openapi.yml
- filename: inscribe-open-banking-api-openapi.yml
  format: yaml
  label: Inscribe Open Banking API
  slug: inscribe-open-banking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inscribe/openapi/inscribe-open-banking-api-openapi.yml
- filename: inscribe-reachability-check-api-openapi.yml
  format: yaml
  label: Inscribe Reachability Check API
  slug: inscribe-reachability-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inscribe/openapi/inscribe-reachability-check-api-openapi.yml
- filename: inscribe-transactions-api-openapi.yml
  format: yaml
  label: Inscribe Transactions API
  slug: inscribe-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inscribe/openapi/inscribe-transactions-api-openapi.yml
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
    stance: allowed
    text: The Services may use one or more third-party artificial intelligence or machine learning service providers (each, a “Model Provider”).
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.inscribe.ai/llms.txt
    x-probed: https://www.inscribe.ai
  train_ai:
    stance: allowed
    text: Inscribe will be free (during and after the Term) to (a) use such Training Data and Analytics Data to improve and enhance the Services and for other development, diagnostic and corrective purposes in connection with the Services and other Inscribe offerings (including for training models)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Inscribe
provenance_date: '2026-11-09'
provider_name: Inscribe
provider_slug: inscribe
slug: inscribe-ai-preferences
source_date: '2026-11-09'
source_filename: inscribe-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.inscribe.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Inscribe\naid: inscribe\nurl: https://www.inscribe.ai/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Inscribe will be free (during and after the Term) to (a) use such Training Data and Analytics Data to improve\n    and enhance the Services and for other development, diagnostic and corrective purposes in connection with the\n    Services and other Inscribe offerings (including for training models)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services may use one or more third-party artificial intelligence or machine learning service providers\n\
  \    (each, a “Model Provider”).\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.inscribe.ai/llms.txt\n  x-probed: https://www.inscribe.ai\n"
source_yaml_url: https://artifacts.apis.io/inscribe/ai-preferences/inscribe-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Inscribe's own page on 2026-11-09.
synthetic: false
tags:
- Fraud Prevention
- Document Verification
- Financial Services
- KYC
- KYB
- Bank Statements
- Paystubs
- Identity Verification
- Risk Management
- Fintech
- Artificial Intelligence
- Machine Learning
---
