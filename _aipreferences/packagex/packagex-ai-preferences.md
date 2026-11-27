---
api_specs:
- filename: packagex-shipments-api-openapi.yml
  format: yaml
  label: PackageX Shipments API
  slug: packagex-shipments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/packagex/openapi/packagex-shipments-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Customer shall not bypass or disable metering, telemetry, or license controls. Any such attempt will be considered a material breach.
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
    llms_txt_url: https://packagex.io/llms.txt
    x-probed: https://packagex.io
  train_ai:
    stance: prohibited
    text: Customer grants PackageX the limited, non-exclusive right to use the Customer Data solely for the purpose of providing the Services to Customer
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: PackageX
provenance_date: '2026-11-10'
provider_name: PackageX
provider_slug: packagex
slug: packagex-ai-preferences
source_date: '2026-11-10'
source_filename: packagex-ai-preferences.yml
source_heading: AI Preferences
source_page: https://packagex.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PackageX\naid: packagex\nurl: https://packagex.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Customer grants PackageX the limited, non-exclusive right to use the Customer Data solely for the purpose\n    of providing the Services to Customer\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Customer shall not bypass or disable metering, telemetry, or license controls. Any such attempt will be\n    considered a material breach.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://packagex.io/llms.txt\n  x-probed: https://packagex.io\n"
source_yaml_url: https://artifacts.apis.io/packagex/ai-preferences/packagex-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from PackageX's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Logistics
- Shipping
- Supply Chain
- Computer Vision
- OCR
- Package Tracking
- Fulfillment
---
