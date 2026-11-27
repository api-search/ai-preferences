---
api_specs:
- filename: takehomeapi-com-compare-api-openapi.yml
  format: yaml
  label: takehomeapi-com Compare API
  slug: takehomeapi-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/takehomeapi-com/openapi/takehomeapi-com-compare-api-openapi.yml
- filename: takehomeapi-com-rates-api-openapi.yml
  format: yaml
  label: takehomeapi-com Rates API
  slug: takehomeapi-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/takehomeapi-com/openapi/takehomeapi-com-rates-api-openapi.yml
- filename: takehomeapi-com-take-home-api-openapi.yml
  format: yaml
  label: takehomeapi-com Take Home API
  slug: takehomeapi-com-take-home-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/takehomeapi-com/openapi/takehomeapi-com-take-home-api-openapi.yml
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
    stance: conditional
    text: AI agents paying per call (where offered) pay the listed price for each successful call. Those payments are final.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://takehomeapi.com/llms.txt
    x-probed: https://takehomeapi.com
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
name: takehomeapi-com
provenance_date: '2026-11-10'
provider_name: takehomeapi-com
provider_slug: takehomeapi-com
slug: takehomeapi-com-ai-preferences
source_date: '2026-11-10'
source_filename: takehomeapi-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://takehomeapi.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: takehomeapi-com\naid: takehomeapi-com\nurl: https://takehomeapi.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: conditional\n  text: AI agents paying per call (where offered) pay the listed price for each successful call. Those payments\n    are final.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://takehomeapi.com/llms.txt\n\
  \  x-probed: https://takehomeapi.com\n"
source_yaml_url: https://artifacts.apis.io/takehomeapi-com/ai-preferences/takehomeapi-com-ai-preferences.yml
stated_fields:
- agent_purchases
summary_line: 1 quoted statement, read from takehomeapi-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- United Kingdom
- Finance
- Tax
- Payroll
---
