---
api_specs:
- filename: fazz-disbursements-api-openapi.yml
  format: yaml
  label: Fazz Disbursements API
  slug: fazz-disbursements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazz/openapi/fazz-disbursements-api-openapi.yml
- filename: fazz-payment-methods-api-openapi.yml
  format: yaml
  label: Fazz Payment Methods API
  slug: fazz-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazz/openapi/fazz-payment-methods-api-openapi.yml
- filename: fazz-payments-api-openapi.yml
  format: yaml
  label: Fazz Payments API
  slug: fazz-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazz/openapi/fazz-payments-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: meluncurkan program atau skrip, termasuk namun tidak terbatas pada spider web, perayap web, robot web, semut web, pengindeks web, bot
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
    x-probed: https://fazz.com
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
name: Fazz
provenance_date: '2026-11-09'
provider_name: Fazz
provider_slug: fazz
slug: fazz-ai-preferences
source_date: '2026-11-09'
source_filename: fazz-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fazz.com/terms-and-conditions/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fazz\naid: fazz\nurl: https://fazz.com/terms-and-conditions/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: meluncurkan program atau skrip, termasuk namun tidak terbatas pada spider web, perayap web, robot web, semut\n    web, pengindeks web, bot\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: null\n  x-probed: https://fazz.com\n"
source_yaml_url: https://artifacts.apis.io/fazz/ai-preferences/fazz-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Fazz's own page on 2026-11-09.
synthetic: false
tags:
- Fintech
- Payments
- Business Banking
- Disbursements
- Southeast Asia
- Pay Now
- Virtual Accounts
---
