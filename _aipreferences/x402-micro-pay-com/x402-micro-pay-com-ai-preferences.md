---
api_specs:
- filename: x402-micro-pay-com-openapi-generated.yml
  format: yaml
  label: x402-micro-pay-com API
  slug: x402-micro-pay-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402-micro-pay-com/openapi/_ae-authored/x402-micro-pay-com-openapi-generated.yml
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
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: research and ai-detector can also send the query or text to OpenRouter, an LLM API, when that option is turned on for the server.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://x402-micro-pay.com/llms.txt
    x-probed: https://x402-micro-pay.com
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
name: x402-micro-pay-com
provenance_date: '2026-11-10'
provider_name: x402-micro-pay-com
provider_slug: x402-micro-pay-com
slug: x402-micro-pay-com-ai-preferences
source_date: '2026-11-10'
source_filename: x402-micro-pay-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://x402-micro-pay.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: x402-micro-pay-com\naid: x402-micro-pay-com\nurl: https://x402-micro-pay.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: research and ai-detector can also send the query or text to OpenRouter, an LLM API, when that option is\n    turned on for the server.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n\
  \  llms_txt_url: https://x402-micro-pay.com/llms.txt\n  x-probed: https://x402-micro-pay.com\n"
source_yaml_url: https://artifacts.apis.io/x402-micro-pay-com/ai-preferences/x402-micro-pay-com-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from x402-micro-pay-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Payments
- Microservices
- Marketplace
---
