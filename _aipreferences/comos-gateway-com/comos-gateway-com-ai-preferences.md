---
api_specs:
- filename: comos-gateway-com-actions-api-openapi.yml
  format: yaml
  label: comos-gateway-com Actions API
  slug: comos-gateway-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comos-gateway-com/openapi/comos-gateway-com-actions-api-openapi.yml
- filename: comos-gateway-com-tools-api-openapi.yml
  format: yaml
  label: comos-gateway-com Tools API
  slug: comos-gateway-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comos-gateway-com/openapi/comos-gateway-com-tools-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: All actions taken by an authorized AI client within the scopes you granted are deemed Merchant-authorized and binding on the Merchant
  agent_onboarding:
    stance: conditional
    text: A manager may be operated by a person or by an AI agent, and admittance does not distinguish between them.
  agent_purchases:
    stance: conditional
    text: This includes actions that result in financial charges (such as placing an order or spending Coms)
  ai_use:
    stance: conditional
    text: By uploading Merchant Content, you grant ComOS a non-exclusive, worldwide, royalty-free license to use, store, process, and route such content solely for the purpose of providing the Service — including routing it to connected AI clients you have authorized.
  signals:
    ai_txt_url: https://comos-gateway.com/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://comos-gateway.com/llms.txt
    x-probed: https://comos-gateway.com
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
name: comos-gateway-com
provenance_date: '2026-11-09'
provider_name: comos-gateway-com
provider_slug: comos-gateway-com
slug: comos-gateway-com-ai-preferences
source_date: '2026-11-09'
source_filename: comos-gateway-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://comos-gateway.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: comos-gateway-com\naid: comos-gateway-com\nurl: https://comos-gateway.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: By uploading Merchant Content, you grant ComOS a non-exclusive, worldwide, royalty-free license to use,\n    store, process, and route such content solely for the purpose of providing the Service — including routing it\n    to connected AI clients you have authorized.\nagent_onboarding:\n  stance: conditional\n  text: A manager may be operated by a person or by an AI agent,\
  \ and admittance does not distinguish between them.\nagent_actions:\n  stance: conditional\n  text: All actions taken by an authorized AI client within the scopes you granted are deemed Merchant-authorized\n    and binding on the Merchant\nagent_purchases:\n  stance: conditional\n  text: This includes actions that result in financial charges (such as placing an order or spending Coms)\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://comos-gateway.com/ai.txt\n  llms_txt_url: https://comos-gateway.com/llms.txt\n  x-probed: https://comos-gateway.com\n"
source_yaml_url: https://artifacts.apis.io/comos-gateway-com/ai-preferences/comos-gateway-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from comos-gateway-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Federation
- On-Premises
- Commerce
---
