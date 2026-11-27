---
api_specs:
- filename: mastercard-gateway-api-merchant-api-openapi.yml
  format: yaml
  label: Mastercard Gateway API Merchant API
  slug: mastercard-gateway-api-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-gateway-api/openapi/mastercard-gateway-api-merchant-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may not use automated systems (e.g., robots, spiders, etc.) to access the Site except by use of an Access Tool.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: in accordance with the specific purpose for which an Access Tool makes it available as described in Mastercard documentation or functionality (“Purpose”)
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://mastercard.com
  train_ai:
    stance: prohibited
    text: may not be used, whether directly or indirectly, to train, fine-tune, or otherwise improve any Third-Party AI
  train_genai:
    stance: prohibited
    text: may not be used, whether directly or indirectly, to train, fine-tune, or otherwise improve any Third-Party AI
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mastercard Gateway API
provenance_date: '2026-11-10'
provider_name: Mastercard Gateway API
provider_slug: mastercard-gateway-api
slug: mastercard-gateway-api-ai-preferences
source_date: '2026-11-10'
source_filename: mastercard-gateway-api-ai-preferences.yml
source_heading: AI Preferences
source_page: https://developer.mastercard.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mastercard Gateway API\naid: mastercard-gateway-api\nurl: https://developer.mastercard.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: may not be used, whether directly or indirectly, to train, fine-tune, or otherwise improve any Third-Party\n    AI\ntrain_genai:\n  stance: prohibited\n  text: may not be used, whether directly or indirectly, to train, fine-tune, or otherwise improve any Third-Party\n    AI\nai_use:\n  stance: conditional\n  text: in accordance with the specific purpose for which an Access Tool makes it available as described in Mastercard\n    documentation\
  \ or functionality (“Purpose”)\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You may not use automated systems (e.g., robots, spiders, etc.) to access the Site except by use of an Access\n    Tool.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://mastercard.com\n"
source_yaml_url: https://artifacts.apis.io/mastercard-gateway-api/ai-preferences/mastercard-gateway-api-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Mastercard Gateway API's own page on 2026-11-10.
synthetic: false
tags:
- Credit Cards
- Gateways
- Payment Processing
- Payments
---
