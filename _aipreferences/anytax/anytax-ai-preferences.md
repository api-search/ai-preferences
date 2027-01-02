---
api_specs:
- filename: anytax-country-api-api-openapi.yml
  format: yaml
  label: AnyTax Country API
  slug: anytax-country-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-country-api-api-openapi.yml
- filename: anytax-elster-import-api-api-openapi.yml
  format: yaml
  label: AnyTax ELSTER Import API
  slug: anytax-elster-import-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-elster-import-api-api-openapi.yml
- filename: anytax-estimator-api-openapi.yml
  format: yaml
  label: AnyTax Estimator API
  slug: anytax-estimator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-estimator-api-openapi.yml
- filename: anytax-filing-api-api-openapi.yml
  format: yaml
  label: AnyTax Filing API
  slug: anytax-filing-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-filing-api-api-openapi.yml
- filename: anytax-filing-eligibility-check-api-openapi.yml
  format: yaml
  label: AnyTax Filing Eligibility Check API
  slug: anytax-filing-eligibility-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-filing-eligibility-check-api-openapi.yml
- filename: anytax-navigation-api-api-openapi.yml
  format: yaml
  label: AnyTax Navigation API
  slug: anytax-navigation-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-navigation-api-api-openapi.yml
- filename: anytax-partner-platform-api-openapi.yml
  format: yaml
  label: AnyTax Partner platform API
  slug: anytax-partner-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-partner-platform-api-openapi.yml
- filename: anytax-public-api-api-openapi.yml
  format: yaml
  label: AnyTax Public API
  slug: anytax-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-public-api-api-openapi.yml
- filename: anytax-question-api-api-openapi.yml
  format: yaml
  label: AnyTax Question API
  slug: anytax-question-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-question-api-api-openapi.yml
- filename: anytax-scenario-api-api-openapi.yml
  format: yaml
  label: AnyTax Scenario API
  slug: anytax-scenario-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-scenario-api-api-openapi.yml
- filename: anytax-tax-saving-tip-api-api-openapi.yml
  format: yaml
  label: AnyTax Tax Saving Tip API
  slug: anytax-tax-saving-tip-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-tax-saving-tip-api-api-openapi.yml
- filename: anytax-user-api-api-openapi.yml
  format: yaml
  label: AnyTax User API
  slug: anytax-user-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-user-api-api-openapi.yml
- filename: anytax-wage-tax-api-api-openapi.yml
  format: yaml
  label: AnyTax Wage Tax API
  slug: anytax-wage-tax-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-wage-tax-api-api-openapi.yml
- filename: anytax-answer-api-api-openapi.yml
  format: yaml
  label: AnyTax Answer API
  slug: anytax-answer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-answer-api-api-openapi.yml
- filename: anytax-auth-api-api-openapi.yml
  format: yaml
  label: AnyTax Auth API
  slug: anytax-auth-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-auth-api-api-openapi.yml
- filename: anytax-eur-api-api-openapi.yml
  format: yaml
  label: AnyTax EÜR API
  slug: anytax-eur-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-eur-api-api-openapi.yml
- filename: anytax-supporting-documents-api-openapi.yml
  format: yaml
  label: AnyTax Supporting documents API
  slug: anytax-supporting-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anytax/openapi/anytax-supporting-documents-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: ohne die vorherige ausdrückliche Zustimmung von AnyTax automatisierte Abfragen oder Massenverarbeitungen durchführen.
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
    x-probed: https://anytax.io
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
name: AnyTax
provenance_date: '2026-11-09'
provider_name: AnyTax
provider_slug: anytax
slug: anytax-ai-preferences
source_date: '2026-11-09'
source_filename: anytax-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.anytax.io/legal-terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AnyTax\naid: anytax\nurl: https://www.anytax.io/legal-terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: ohne die vorherige ausdrückliche Zustimmung von AnyTax automatisierte Abfragen oder Massenverarbeitungen\n    durchführen.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://anytax.io\n"
source_yaml_url: https://artifacts.apis.io/anytax/ai-preferences/anytax-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from AnyTax's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Fintech
- Tax
- Integration
- Banking
- Tax Planning
- White Label
- Compliance
---
