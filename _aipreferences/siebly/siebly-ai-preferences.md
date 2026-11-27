---
api_specs:
- filename: siebly-openapi-generated.yml
  format: yaml
  label: Siebly API
  slug: siebly-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siebly/openapi/_ae-authored/siebly-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Do not use the Services for any unlawful, deceptive, exploitative, or malicious purpose, including market manipulation, unauthorised data scraping, or violating exchange rate limits.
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
    llms_txt_url: https://siebly.io/llms.txt
    x-probed: https://siebly.io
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
name: Siebly
provenance_date: '2026-11-10'
provider_name: Siebly
provider_slug: siebly
slug: siebly-ai-preferences
source_date: '2026-11-10'
source_filename: siebly-ai-preferences.yml
source_heading: AI Preferences
source_page: https://siebly.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Siebly\naid: siebly\nurl: https://siebly.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Do not use the Services for any unlawful, deceptive, exploitative, or malicious purpose, including market\n    manipulation, unauthorised data scraping, or violating exchange rate limits.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: https://siebly.io/llms.txt\n  x-probed: https://siebly.io\n"
source_yaml_url: https://artifacts.apis.io/siebly/ai-preferences/siebly-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Siebly's own page on 2026-11-10.
synthetic: false
tags:
- SDK
- Cryptocurrency
- JavaScript
- TypeScript
- Exchange
---
