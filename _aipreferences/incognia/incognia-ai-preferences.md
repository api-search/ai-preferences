---
api_specs:
- filename: incognia-authentication-api-openapi.yml
  format: yaml
  label: Incognia Authentication API
  slug: incognia-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/incognia/openapi/incognia-authentication-api-openapi.yml
- filename: incognia-feedback-api-openapi.yml
  format: yaml
  label: Incognia Feedback API
  slug: incognia-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/incognia/openapi/incognia-feedback-api-openapi.yml
- filename: incognia-onboarding-api-openapi.yml
  format: yaml
  label: Incognia Onboarding API
  slug: incognia-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/incognia/openapi/incognia-onboarding-api-openapi.yml
- filename: incognia-transactions-api-openapi.yml
  format: yaml
  label: Incognia Transactions API
  slug: incognia-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/incognia/openapi/incognia-transactions-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, search or retrieval application, or any other manual or automatic device or process to retrieve, index, data-mine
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
    x-probed: https://www.incognia.com
  train_ai:
    stance: allowed
    text: The Personal Data collected by Incognia may be used to improve the algorithms of Incognia's technology in order to generate more assertive Risk Assessments for the Client.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Incognia
provenance_date: '2026-11-09'
provider_name: Incognia
provider_slug: incognia
slug: incognia-ai-preferences
source_date: '2026-11-09'
source_filename: incognia-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.incognia.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Incognia\naid: incognia\nurl: https://www.incognia.com/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: The Personal Data collected by Incognia may be used to improve the algorithms of Incognia's technology in\n    order to generate more assertive Risk Assessments for the Client.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, search or retrieval application, or any other manual or automatic device or process\n  \
  \  to retrieve, index, data-mine\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.incognia.com\n"
source_yaml_url: https://artifacts.apis.io/incognia/ai-preferences/incognia-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Incognia's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cybersecurity
- Fraud Prevention
- Device Fingerprinting
- Location Identity
- Identity Verification
- Risk Assessment
- Authentication
- Fintech
---
