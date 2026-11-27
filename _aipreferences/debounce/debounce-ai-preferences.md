---
api_specs:
- filename: debounce-account-management-api-openapi.yml
  format: yaml
  label: DeBounce Account Management API
  slug: debounce-account-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debounce/openapi/debounce-account-management-api-openapi.yml
- filename: debounce-debounce-disposable-email-detector-api-api-openapi.yml
  format: yaml
  label: DeBounce Disposable Email Detector API
  slug: debounce-debounce-disposable-email-detector-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debounce/openapi/debounce-debounce-disposable-email-detector-api-api-openapi.yml
- filename: debounce-debounce-email-validation-api-api-openapi.yml
  format: yaml
  label: DeBounce Email Validation API
  slug: debounce-debounce-email-validation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debounce/openapi/debounce-debounce-email-validation-api-api-openapi.yml
- filename: debounce-reverse-api-openapi.yml
  format: yaml
  label: DeBounce Reverse API
  slug: debounce-reverse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debounce/openapi/debounce-reverse-api-openapi.yml
- filename: debounce-status-api-openapi.yml
  format: yaml
  label: DeBounce Status API
  slug: debounce-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debounce/openapi/debounce-status-api-openapi.yml
- filename: debounce-upload-api-openapi.yml
  format: yaml
  label: DeBounce Upload API
  slug: debounce-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debounce/openapi/debounce-upload-api-openapi.yml
- filename: debounce-usage-api-openapi.yml
  format: yaml
  label: DeBounce Usage API
  slug: debounce-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debounce/openapi/debounce-usage-api-openapi.yml
claim_count: 1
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
    llms_txt_url: https://debounce.com/llms.txt
    x-probed: https://debounce.com
  train_ai:
    stance: prohibited
    text: DeBounce does not sell, share or use your data in any other way than validating email addresses.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: DeBounce
provenance_date: '2026-11-09'
provider_name: DeBounce
provider_slug: debounce
slug: debounce-ai-preferences
source_date: '2026-11-09'
source_filename: debounce-ai-preferences.yml
source_heading: AI Preferences
source_page: https://debounce.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: DeBounce\naid: debounce\nurl: https://debounce.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: DeBounce does not sell, share or use your data in any other way than validating email addresses.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://debounce.com/llms.txt\n  x-probed:\
  \ https://debounce.com\n"
source_yaml_url: https://artifacts.apis.io/debounce/ai-preferences/debounce-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from DeBounce's own page on 2026-11-09.
synthetic: false
tags:
- Email Verification
- Deliverability
- Disposable Email Detection
- MX Records
- Bulk Email Validation
- Data Enrichment
- Syntax Validation
- Reverse Email Lookup
- Logo API
- A2A
---
