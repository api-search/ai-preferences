---
api_specs:
- filename: wingspan-1099-operations-api-openapi.yml
  format: yaml
  label: Wingspan 1099 Operations API
  slug: wingspan-1099-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-1099-operations-api-openapi.yml
- filename: wingspan-banking-management-api-openapi.yml
  format: yaml
  label: Wingspan Banking Management API
  slug: wingspan-banking-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-banking-management-api-openapi.yml
- filename: wingspan-bulk-operations-api-openapi.yml
  format: yaml
  label: Wingspan Bulk Operations API
  slug: wingspan-bulk-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-bulk-operations-api-openapi.yml
- filename: wingspan-client-management-api-openapi.yml
  format: yaml
  label: Wingspan Client Management API
  slug: wingspan-client-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-client-management-api-openapi.yml
- filename: wingspan-collaborator-management-api-openapi.yml
  format: yaml
  label: Wingspan Collaborator Management API
  slug: wingspan-collaborator-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-collaborator-management-api-openapi.yml
- filename: wingspan-custom-field-management-api-openapi.yml
  format: yaml
  label: Wingspan Custom Field Management API
  slug: wingspan-custom-field-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-custom-field-management-api-openapi.yml
- filename: wingspan-deprecated-api-openapi.yml
  format: yaml
  label: Wingspan Deprecated API
  slug: wingspan-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-deprecated-api-openapi.yml
- filename: wingspan-document-signing-and-eligibility-api-openapi.yml
  format: yaml
  label: Wingspan Document Signing and Eligibility API
  slug: wingspan-document-signing-and-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-document-signing-and-eligibility-api-openapi.yml
- filename: wingspan-invoice-management-api-openapi.yml
  format: yaml
  label: Wingspan Invoice Management API
  slug: wingspan-invoice-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-invoice-management-api-openapi.yml
- filename: wingspan-merchant-category-codes-api-openapi.yml
  format: yaml
  label: Wingspan Merchant Category Codes API
  slug: wingspan-merchant-category-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-merchant-category-codes-api-openapi.yml
- filename: wingspan-payables-management-api-openapi.yml
  format: yaml
  label: Wingspan Payables Management API
  slug: wingspan-payables-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-payables-management-api-openapi.yml
- filename: wingspan-payroll-settings-api-openapi.yml
  format: yaml
  label: Wingspan Payroll Settings API
  slug: wingspan-payroll-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-payroll-settings-api-openapi.yml
- filename: wingspan-reporting-and-analytics-api-openapi.yml
  format: yaml
  label: Wingspan Reporting and Analytics API
  slug: wingspan-reporting-and-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-reporting-and-analytics-api-openapi.yml
- filename: wingspan-service-settings-api-openapi.yml
  format: yaml
  label: Wingspan Service Settings API
  slug: wingspan-service-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-service-settings-api-openapi.yml
- filename: wingspan-wingspan-wallet-api-openapi.yml
  format: yaml
  label: Wingspan Wallet API
  slug: wingspan-wingspan-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-wingspan-wallet-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you shall not launch any automated system, including without limitation, "robots," "spiders," "offline readers," etc., that accesses the Site in a manner that sends more request messages to the Wingspan servers in a given period of time than a human can reasonably produce in the same period by using a conventional on-line web browser.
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
    llms_txt_url: https://www.wingspan.app/llms.txt
    x-probed: https://www.wingspan.app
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
name: Wingspan
provenance_date: '2026-11-10'
provider_name: Wingspan
provider_slug: wingspan
slug: wingspan-ai-preferences
source_date: '2026-11-10'
source_filename: wingspan-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.wingspan.app/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Wingspan\naid: wingspan\nurl: https://www.wingspan.app/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you shall not launch any automated system, including without limitation, \"robots,\" \"spiders,\" \"offline readers,\"\n    etc., that accesses the Site in a manner that sends more request messages to the Wingspan servers in a given\n    period of time than a\
  \ human can reasonably produce in the same period by using a conventional on-line web browser.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.wingspan.app/llms.txt\n  x-probed: https://www.wingspan.app\n"
source_yaml_url: https://artifacts.apis.io/wingspan/ai-preferences/wingspan-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Wingspan's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Payments
- Payroll
- Contractors
- Invoicing
- Tax
- Fintech
- Freelance Economy
---
