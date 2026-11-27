---
api_specs:
- filename: funding-circle-decisions-api-openapi.yml
  format: yaml
  label: Funding Circle Decisions API
  slug: funding-circle-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/funding-circle/openapi/funding-circle-decisions-api-openapi.yml
- filename: funding-circle-documents-api-openapi.yml
  format: yaml
  label: Funding Circle Documents API
  slug: funding-circle-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/funding-circle/openapi/funding-circle-documents-api-openapi.yml
- filename: funding-circle-loan-applications-api-openapi.yml
  format: yaml
  label: Funding Circle Loan Applications API
  slug: funding-circle-loan-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/funding-circle/openapi/funding-circle-loan-applications-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use bots, gaming algorithms or other automated methods to access or engage with the Website or the Funding Circle Platform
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
    x-probed: https://www.fundingcircle.com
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
name: Funding Circle
provenance_date: '2026-11-09'
provider_name: Funding Circle
provider_slug: funding-circle
slug: funding-circle-ai-preferences
source_date: '2026-11-09'
source_filename: funding-circle-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.fundingcircle.com/uk/legal/platform-terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Funding Circle\naid: funding-circle\nurl: https://www.fundingcircle.com/uk/legal/platform-terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use bots, gaming algorithms or other automated methods to access or engage with the Website or the Funding\n    Circle Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://www.fundingcircle.com\n"
source_yaml_url: https://artifacts.apis.io/funding-circle/ai-preferences/funding-circle-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Funding Circle's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Lending
- Small Business
- Fintech
- Loans
- Financial Services
- Payments
---
