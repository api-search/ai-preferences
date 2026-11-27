---
api_specs:
- filename: lendkey-application-contracts-api-openapi.yml
  format: yaml
  label: LendKey Application Contracts API
  slug: lendkey-application-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendkey/openapi/lendkey-application-contracts-api-openapi.yml
- filename: lendkey-applications-api-openapi.yml
  format: yaml
  label: LendKey Applications API
  slug: lendkey-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendkey/openapi/lendkey-applications-api-openapi.yml
- filename: lendkey-auth-api-openapi.yml
  format: yaml
  label: LendKey Auth API
  slug: lendkey-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendkey/openapi/lendkey-auth-api-openapi.yml
- filename: lendkey-authentication-api-openapi.yml
  format: yaml
  label: LendKey Authentication API
  slug: lendkey-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendkey/openapi/lendkey-authentication-api-openapi.yml
- filename: lendkey-credit-risk-api-openapi.yml
  format: yaml
  label: LendKey Credit Risk API
  slug: lendkey-credit-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendkey/openapi/lendkey-credit-risk-api-openapi.yml
- filename: lendkey-disbursements-api-openapi.yml
  format: yaml
  label: LendKey Disbursements API
  slug: lendkey-disbursements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendkey/openapi/lendkey-disbursements-api-openapi.yml
- filename: lendkey-email-api-openapi.yml
  format: yaml
  label: LendKey Email API
  slug: lendkey-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendkey/openapi/lendkey-email-api-openapi.yml
- filename: lendkey-internal-api-openapi.yml
  format: yaml
  label: LendKey Internal API
  slug: lendkey-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendkey/openapi/lendkey-internal-api-openapi.yml
- filename: lendkey-leads-api-openapi.yml
  format: yaml
  label: LendKey Leads API
  slug: lendkey-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendkey/openapi/lendkey-leads-api-openapi.yml
- filename: lendkey-ledger-management-api-openapi.yml
  format: yaml
  label: LendKey Ledger Management API
  slug: lendkey-ledger-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendkey/openapi/lendkey-ledger-management-api-openapi.yml
- filename: lendkey-lender-templates-api-openapi.yml
  format: yaml
  label: LendKey Lender Templates API
  slug: lendkey-lender-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendkey/openapi/lendkey-lender-templates-api-openapi.yml
- filename: lendkey-loans-api-openapi.yml
  format: yaml
  label: LendKey Loans API
  slug: lendkey-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendkey/openapi/lendkey-loans-api-openapi.yml
- filename: lendkey-onboarding-api-openapi.yml
  format: yaml
  label: LendKey Onboarding API
  slug: lendkey-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendkey/openapi/lendkey-onboarding-api-openapi.yml
- filename: lendkey-payments-api-openapi.yml
  format: yaml
  label: LendKey Payments API
  slug: lendkey-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendkey/openapi/lendkey-payments-api-openapi.yml
- filename: lendkey-webhooks-api-openapi.yml
  format: yaml
  label: LendKey Webhooks API
  slug: lendkey-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lendkey/openapi/lendkey-webhooks-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any automated procedure to gather information or data from the Website by means of what is commonly called a "bot" or otherwise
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
    llms_txt_url: https://www.lendkey.com/llms.txt
    x-probed: https://www.lendkey.com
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
name: LendKey
provenance_date: '2026-11-09'
provider_name: LendKey
provider_slug: lendkey
slug: lendkey-ai-preferences
source_date: '2026-11-09'
source_filename: lendkey-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.lendkey.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: LendKey\naid: lendkey\nurl: https://www.lendkey.com/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any automated procedure to gather information or data from the Website by means of what is commonly\n    called a \"bot\" or otherwise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://www.lendkey.com/llms.txt\n  x-probed: https://www.lendkey.com\n"
source_yaml_url: https://artifacts.apis.io/lendkey/ai-preferences/lendkey-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from LendKey's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Lending
- Loans
- Student Loans
- Credit Union
- Banking
- Loan Origination
- Financial Services
- Payments
- E-Signature
- Treasury
---
