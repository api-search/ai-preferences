---
api_specs:
- filename: subotiz-com-checkout-session-api-openapi.yml
  format: yaml
  label: subotiz-com Checkout Session API
  slug: subotiz-com-checkout-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-checkout-session-api-openapi.yml
- filename: subotiz-com-customer-api-openapi.yml
  format: yaml
  label: subotiz-com Customer API
  slug: subotiz-com-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-customer-api-openapi.yml
- filename: subotiz-com-customer-portal-api-openapi.yml
  format: yaml
  label: subotiz-com Customer Portal API
  slug: subotiz-com-customer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-customer-portal-api-openapi.yml
- filename: subotiz-com-default-api-openapi.yml
  format: yaml
  label: subotiz-com 争议 API
  slug: subotiz-com-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-default-api-openapi.yml
- filename: subotiz-com-discount-api-openapi.yml
  format: yaml
  label: subotiz-com Discount API
  slug: subotiz-com-discount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-discount-api-openapi.yml
- filename: subotiz-com-invoice-api-openapi.yml
  format: yaml
  label: subotiz-com Invoice API
  slug: subotiz-com-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-invoice-api-openapi.yml
- filename: subotiz-com-payment-api-openapi.yml
  format: yaml
  label: subotiz-com Payment API
  slug: subotiz-com-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-payment-api-openapi.yml
- filename: subotiz-com-price-api-openapi.yml
  format: yaml
  label: subotiz-com Price API
  slug: subotiz-com-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-price-api-openapi.yml
- filename: subotiz-com-product-api-openapi.yml
  format: yaml
  label: subotiz-com Product API
  slug: subotiz-com-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-product-api-openapi.yml
- filename: subotiz-com-refund-api-openapi.yml
  format: yaml
  label: subotiz-com Refund API
  slug: subotiz-com-refund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-refund-api-openapi.yml
- filename: subotiz-com-subscription-api-openapi.yml
  format: yaml
  label: subotiz-com Subscription API
  slug: subotiz-com-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-subscription-api-openapi.yml
- filename: subotiz-com-trade-api-openapi.yml
  format: yaml
  label: subotiz-com Trade API
  slug: subotiz-com-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-trade-api-openapi.yml
- filename: subotiz-com-webhook-api-openapi.yml
  format: yaml
  label: subotiz-com Webhook API
  slug: subotiz-com-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subotiz-com/openapi/subotiz-com-webhook-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to access the Services or monitor any material or information from the Services using any robot, spider, scraper, or other automated means.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: We may offer AI-powered features as part of the Services through third party providers (“ AI Services ”). Your use of the AI Services is subject to these Terms and any applicable third party terms.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.subotiz.com/llms.txt
    x-probed: https://subotiz.com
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
name: subotiz-com
provenance_date: '2026-11-10'
provider_name: subotiz-com
provider_slug: subotiz-com
slug: subotiz-com-ai-preferences
source_date: '2026-11-10'
source_filename: subotiz-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.subotiz.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: subotiz-com\naid: subotiz-com\nurl: https://www.subotiz.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: We may offer AI-powered features as part of the Services through third party providers (“ AI Services ”).\n    Your use of the AI Services is subject to these Terms and any applicable third party terms.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to access the Services or monitor any material\
  \ or information from the Services using any\n    robot, spider, scraper, or other automated means.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.subotiz.com/llms.txt\n  x-probed: https://subotiz.com\n"
source_yaml_url: https://artifacts.apis.io/subotiz-com/ai-preferences/subotiz-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from subotiz-com's own page on 2026-11-10.
synthetic: false
tags:
- Payments
- Artificial Intelligence
- Billing
- Software-as-a-Service
- Fintech
- Company
---
