---
api_specs:
- filename: clearedpay-xyz-v1-openapi.json
  format: json
  label: Cleared Protocol API V1 API
  slug: cleared-protocol-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clearedpay-xyz/openapi/_original/clearedpay-xyz-v1-openapi.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated means to access the Services except through our published APIs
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
    llms_txt_url: https://clearedpay.xyz/llms.txt
    x-probed: https://clearedpay.xyz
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
name: Cleared
provenance_date: '2026-11-09'
provider_name: Cleared
provider_slug: clearedpay-xyz
slug: clearedpay-xyz-ai-preferences
source_date: '2026-11-09'
source_filename: clearedpay-xyz-ai-preferences.yml
source_heading: AI Preferences
source_page: https://clearedpay.xyz/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cleared\naid: clearedpay-xyz\nurl: https://clearedpay.xyz/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated means to access the Services except through our published APIs\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://clearedpay.xyz/llms.txt\n  x-probed: https://clearedpay.xyz\n"
source_yaml_url: https://artifacts.apis.io/clearedpay-xyz/ai-preferences/clearedpay-xyz-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Cleared's own page on 2026-11-09.
synthetic: false
tags:
- Payments
- USDC
- Invoicing
- Blockchain
- Contractor
---
