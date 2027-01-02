---
api_specs:
- filename: gcash-openapi-generated.yml
  format: yaml
  label: GCash API
  slug: gcash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gcash/openapi/_ae-authored/gcash-openapi-generated.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any “deep-link”, “page-scrape”, “robot”, “spider” or other automatic devices, programs, algorithms, or methodology, or any similar or equivalent manual process, to access, acquire, copy or monitor any part of the GCash App and GCash Services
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
    x-probed: https://new.gcash.com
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
name: GCash
provenance_date: '2026-11-09'
provider_name: GCash
provider_slug: gcash
slug: gcash-ai-preferences
source_date: '2026-11-09'
source_filename: gcash-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gcash.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: GCash\naid: gcash\nurl: https://gcash.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any “deep-link”, “page-scrape”, “robot”, “spider” or other automatic devices, programs, algorithms,\n    or methodology, or any similar or equivalent manual process, to access, acquire, copy or monitor any part of\n    the GCash App and GCash Services\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://new.gcash.com\n"
source_yaml_url: https://artifacts.apis.io/gcash/ai-preferences/gcash-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from GCash's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Payments
- Mobile Wallet
- E-Money
- Fintech
- Digital Payments
- Philippines
- QR Payments
---
