---
api_specs:
- filename: ramp-accounts-api-openapi.yml
  format: yaml
  label: Ramp Accounts API
  slug: ramp-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-accounts-api-openapi.yml
- filename: ramp-audit-logs-api-openapi.yml
  format: yaml
  label: Ramp Audit Logs API
  slug: ramp-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-audit-logs-api-openapi.yml
- filename: ramp-bills-api-openapi.yml
  format: yaml
  label: Ramp Bills API
  slug: ramp-bills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-bills-api-openapi.yml
- filename: ramp-cards-api-openapi.yml
  format: yaml
  label: Ramp Cards API
  slug: ramp-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-cards-api-openapi.yml
- filename: ramp-departments-api-openapi.yml
  format: yaml
  label: Ramp Departments API
  slug: ramp-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-departments-api-openapi.yml
- filename: ramp-locations-api-openapi.yml
  format: yaml
  label: Ramp Locations API
  slug: ramp-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-locations-api-openapi.yml
- filename: ramp-reimbursements-api-openapi.yml
  format: yaml
  label: Ramp Reimbursements API
  slug: ramp-reimbursements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-reimbursements-api-openapi.yml
- filename: ramp-statements-api-openapi.yml
  format: yaml
  label: Ramp Statements API
  slug: ramp-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-statements-api-openapi.yml
- filename: ramp-transactions-api-openapi.yml
  format: yaml
  label: Ramp Transactions API
  slug: ramp-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-transactions-api-openapi.yml
- filename: ramp-users-api-openapi.yml
  format: yaml
  label: Ramp Users API
  slug: ramp-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-users-api-openapi.yml
- filename: ramp-vendors-api-openapi.yml
  format: yaml
  label: Ramp Vendors API
  slug: ramp-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-vendors-api-openapi.yml
- filename: ramp-health-api-openapi.yml
  format: yaml
  label: Ramp Health API
  slug: ramp-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-health-api-openapi.yml
- filename: ramp-legacy-api-openapi.yml
  format: yaml
  label: Ramp Legacy API
  slug: ramp-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-legacy-api-openapi.yml
- filename: ramp-oauth-api-openapi.yml
  format: yaml
  label: Ramp OAuth API
  slug: ramp-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-oauth-api-openapi.yml
- filename: ramp-ramp-data-api-openapi.yml
  format: yaml
  label: Ramp Ramp Data API
  slug: ramp-ramp-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-ramp-data-api-openapi.yml
- filename: ramp-register-api-openapi.yml
  format: yaml
  label: Ramp Register API
  slug: ramp-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ramp/openapi/ramp-register-api-openapi.yml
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
    text: The Service is supported by artificial intelligence and machine learning (“AI”) systems, and Company acknowledges that artificial intelligence may generate inaccurate, incomplete, non-unique, outdated, offensive, or misleading outputs.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://ramp.com
  train_ai:
    stance: prohibited
    text: Without prior written consent from Ramp, Company shall not use the Services or any other Ramp Property to develop or train machine learning models or other types of artificial intelligence (AI).
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Ramp
provenance_date: '2026-11-10'
provider_name: Ramp
provider_slug: ramp
slug: ramp-ai-preferences
source_date: '2026-11-10'
source_filename: ramp-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ramp.com/legal/customer-terms/platform-agreement/platform-agreement#11-services
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Ramp\naid: ramp\nurl: https://ramp.com/legal/customer-terms/platform-agreement/platform-agreement#11-services\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: Without prior written consent from Ramp, Company shall not use the Services or any other Ramp Property to\n    develop or train machine learning models or other types of artificial intelligence (AI).\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: The Service is supported by artificial intelligence and machine learning (“AI”) systems, and Company acknowledges\n    that artificial\
  \ intelligence may generate inaccurate, incomplete, non-unique, outdated, offensive, or misleading\n    outputs.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ramp.com\n"
source_yaml_url: https://artifacts.apis.io/ramp/ai-preferences/ramp-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Ramp's own page on 2026-11-10.
synthetic: false
tags:
- Finance
- Spend Management
- Corporate Cards
- Expense Management
- Accounts Payable
- Bill Pay
- Accounting
- Reimbursement
---
