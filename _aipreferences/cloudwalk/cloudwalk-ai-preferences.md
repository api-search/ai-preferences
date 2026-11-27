---
api_specs:
- filename: cloudwalk-checkout-links-api-openapi.yml
  format: yaml
  label: CloudWalk Checkout Links API
  slug: cloudwalk-checkout-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudwalk/openapi/cloudwalk-checkout-links-api-openapi.yml
- filename: cloudwalk-infinitepay-checkout-api-api-openapi.yml
  format: yaml
  label: CloudWalk InfinitePay Checkout API
  slug: cloudwalk-infinitepay-checkout-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudwalk/openapi/cloudwalk-infinitepay-checkout-api-api-openapi.yml
- filename: cloudwalk-payments-api-openapi.yml
  format: yaml
  label: CloudWalk Payments API
  slug: cloudwalk-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudwalk/openapi/cloudwalk-payments-api-openapi.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: null
    x-probed: https://www.cloudwalk.io
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: allowed
    text: 'para: (a) melhorar e manter nossos produtos de IA generativa e para outros fins comerciais'
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CloudWalk
provenance_date: '2026-11-09'
provider_name: CloudWalk
provider_slug: cloudwalk
slug: cloudwalk-ai-preferences
source_date: '2026-11-09'
source_filename: cloudwalk-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.infinitepay.io/legal/termos-de-uso
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CloudWalk\naid: cloudwalk\nurl: https://www.infinitepay.io/legal/termos-de-uso\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: allowed\n  text: 'para: (a) melhorar e manter nossos produtos de IA generativa e para outros fins comerciais'\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed:\
  \ https://www.cloudwalk.io\n"
source_yaml_url: https://artifacts.apis.io/cloudwalk/ai-preferences/cloudwalk-ai-preferences.yml
stated_fields:
- train_genai
summary_line: 1 quoted statement, read from CloudWalk's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Payments
- Financial Services
- Fintech
- Checkout
- Point-of-Sale
- Acquiring
- Pix
- Brazil
- Banking
- Webhook
- Tap to Pay
---
