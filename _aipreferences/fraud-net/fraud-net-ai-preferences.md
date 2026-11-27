---
api_specs:
- filename: fraud-net-banking-fintech-api-openapi.yml
  format: yaml
  label: Fraud.net Banking / Fintech API
  slug: fraud-net-banking-fintech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fraud-net/openapi/fraud-net-banking-fintech-api-openapi.yml
- filename: fraud-net-commerce-api-openapi.yml
  format: yaml
  label: Fraud.net Commerce API
  slug: fraud-net-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fraud-net/openapi/fraud-net-commerce-api-openapi.yml
- filename: fraud-net-identity-api-openapi.yml
  format: yaml
  label: Fraud.net Identity API
  slug: fraud-net-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fraud-net/openapi/fraud-net-identity-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to access the Fraud.net Services by any means other than through the interfaces that are provided by Fraud.net.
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
    llms_txt_url: https://www.fraud.net/llms.txt
    x-probed: https://www.fraud.net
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
name: Fraud.net
provenance_date: '2026-11-09'
provider_name: Fraud.net
provider_slug: fraud-net
slug: fraud-net-ai-preferences
source_date: '2026-11-09'
source_filename: fraud-net-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.fraud.net/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fraud.net\naid: fraud-net\nurl: https://www.fraud.net/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to access the Fraud.net Services by any means other than through the interfaces that are provided\n    by Fraud.net.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://www.fraud.net/llms.txt\n  x-probed: https://www.fraud.net\n"
source_yaml_url: https://artifacts.apis.io/fraud-net/ai-preferences/fraud-net-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Fraud.net's own page on 2026-11-09.
synthetic: false
tags:
- Fraud Prevention
- Risk Management
- Commerce
- Payments
- Security
- Compliance
- Identity
- Banking
- Machine Learning
---
