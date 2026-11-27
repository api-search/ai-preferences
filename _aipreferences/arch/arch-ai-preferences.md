---
api_specs:
- filename: arch-accounts-api-openapi.yml
  format: yaml
  label: Arch Accounts API
  slug: arch-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arch/openapi/arch-accounts-api-openapi.yml
- filename: arch-activities-api-openapi.yml
  format: yaml
  label: Arch Activities API
  slug: arch-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arch/openapi/arch-activities-api-openapi.yml
- filename: arch-addepar-api-openapi.yml
  format: yaml
  label: Arch Addepar API
  slug: arch-addepar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arch/openapi/arch-addepar-api-openapi.yml
- filename: arch-authentication-api-openapi.yml
  format: yaml
  label: Arch Authentication API
  slug: arch-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arch/openapi/arch-authentication-api-openapi.yml
- filename: arch-cash-flows-api-openapi.yml
  format: yaml
  label: Arch Cash Flows API
  slug: arch-cash-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arch/openapi/arch-cash-flows-api-openapi.yml
- filename: arch-firms-api-openapi.yml
  format: yaml
  label: Arch Firms API
  slug: arch-firms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arch/openapi/arch-firms-api-openapi.yml
- filename: arch-holdings-api-openapi.yml
  format: yaml
  label: Arch Holdings API
  slug: arch-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arch/openapi/arch-holdings-api-openapi.yml
- filename: arch-investing-entities-api-openapi.yml
  format: yaml
  label: Arch Investing Entities API
  slug: arch-investing-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arch/openapi/arch-investing-entities-api-openapi.yml
- filename: arch-issuing-entities-api-openapi.yml
  format: yaml
  label: Arch Issuing Entities API
  slug: arch-issuing-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arch/openapi/arch-issuing-entities-api-openapi.yml
- filename: arch-lookthroughs-api-openapi.yml
  format: yaml
  label: Arch Lookthroughs API
  slug: arch-lookthroughs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arch/openapi/arch-lookthroughs-api-openapi.yml
- filename: arch-offerings-api-openapi.yml
  format: yaml
  label: Arch Offerings API
  slug: arch-offerings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arch/openapi/arch-offerings-api-openapi.yml
- filename: arch-tasks-api-openapi.yml
  format: yaml
  label: Arch Tasks API
  slug: arch-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arch/openapi/arch-tasks-api-openapi.yml
- filename: arch-tax-documents-api-openapi.yml
  format: yaml
  label: Arch Tax Documents API
  slug: arch-tax-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arch/openapi/arch-tax-documents-api-openapi.yml
- filename: arch-user-roles-api-openapi.yml
  format: yaml
  label: Arch User Roles API
  slug: arch-user-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arch/openapi/arch-user-roles-api-openapi.yml
- filename: arch-users-api-openapi.yml
  format: yaml
  label: Arch Users API
  slug: arch-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arch/openapi/arch-users-api-openapi.yml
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
    text: Power AI-assisted features and workflows, including document analysis, data synthesis, and investment reporting, using third-party AI services, subject to applicable data processing agreements
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://arch.com
  train_ai:
    stance: conditional
    text: Arch may use aggregated or de-identified data, from which individual users and customers cannot reasonably be identified, to develop, train, and improve Arch's own internal models, features, and services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Arch
provenance_date: '2026-11-09'
provider_name: Arch
provider_slug: arch
slug: arch-ai-preferences
source_date: '2026-11-09'
source_filename: arch-ai-preferences.yml
source_heading: AI Preferences
source_page: https://arch.com/legal
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Arch\naid: arch\nurl: https://arch.com/legal\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Arch may use aggregated or de-identified data, from which individual users and customers cannot reasonably\n    be identified, to develop, train, and improve Arch's own internal models, features, and services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Power AI-assisted features and workflows, including document analysis, data synthesis, and investment reporting,\n    using third-party AI services, subject to applicable data processing agreements\nagent_onboarding:\n\
  \  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://arch.com\n"
source_yaml_url: https://artifacts.apis.io/arch/ai-preferences/arch-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Arch's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Private Markets
- Alternative Investments
- Fintech
- Wealth Management
- Investment Administration
- Portfolio Management
- Documents
---
