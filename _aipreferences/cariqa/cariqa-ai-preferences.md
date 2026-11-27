---
api_specs:
- filename: cariqa-billing-details-api-openapi.yml
  format: yaml
  label: Cariqa Billing Details API
  slug: cariqa-billing-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cariqa/openapi/cariqa-billing-details-api-openapi.yml
- filename: cariqa-charging-sessions-api-openapi.yml
  format: yaml
  label: Cariqa Charging Sessions API
  slug: cariqa-charging-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cariqa/openapi/cariqa-charging-sessions-api-openapi.yml
- filename: cariqa-debts-api-openapi.yml
  format: yaml
  label: Cariqa Debts API
  slug: cariqa-debts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cariqa/openapi/cariqa-debts-api-openapi.yml
- filename: cariqa-invoices-api-openapi.yml
  format: yaml
  label: Cariqa Invoices API
  slug: cariqa-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cariqa/openapi/cariqa-invoices-api-openapi.yml
- filename: cariqa-payments-api-openapi.yml
  format: yaml
  label: Cariqa Payments API
  slug: cariqa-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cariqa/openapi/cariqa-payments-api-openapi.yml
- filename: cariqa-stations-api-openapi.yml
  format: yaml
  label: Cariqa Stations API
  slug: cariqa-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cariqa/openapi/cariqa-stations-api-openapi.yml
- filename: cariqa-users-api-openapi.yml
  format: yaml
  label: Cariqa Users API
  slug: cariqa-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cariqa/openapi/cariqa-users-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automated methods or services to access and/or use the Services (e.g. BOT, spider, periodic caching of information stored by Cariqa, or "meta-search")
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
    llms_txt_url: https://www.cariqa.com/llms.txt
    x-probed: https://cariqa.com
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
name: Cariqa
provenance_date: '2026-11-09'
provider_name: Cariqa
provider_slug: cariqa
slug: cariqa-ai-preferences
source_date: '2026-11-09'
source_filename: cariqa-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cariqa.com/en/terms-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cariqa\naid: cariqa\nurl: https://www.cariqa.com/en/terms-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use automated methods or services to access and/or use the Services (e.g. BOT, spider, periodic caching\n    of information stored by Cariqa, or \"meta-search\")\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://www.cariqa.com/llms.txt\n  x-probed: https://cariqa.com\n"
source_yaml_url: https://artifacts.apis.io/cariqa/ai-preferences/cariqa-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Cariqa's own page on 2026-11-09.
synthetic: false
tags:
- Company
- EV Charging
- Electric Vehicles
- Payments
- Mobility
- E-Mobility
- Charge Point Operator
- Energy
---
