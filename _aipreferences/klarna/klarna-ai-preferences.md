---
api_specs:
- filename: klarna-push-notifications-asyncapi.yml
  format: yaml
  label: Klarna Push Notifications
  slug: klarna-push-notifications
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/klarna/asyncapi/klarna-push-notifications-asyncapi.yml
- filename: klarna-captures-api-openapi.yml
  format: yaml
  label: Klarna Captures API
  slug: klarna-captures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarna/openapi/klarna-captures-api-openapi.yml
- filename: klarna-checkout-api-openapi.yml
  format: yaml
  label: Klarna Checkout API
  slug: klarna-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarna/openapi/klarna-checkout-api-openapi.yml
- filename: klarna-customer-token-api-openapi.yml
  format: yaml
  label: Klarna Customer Token API
  slug: klarna-customer-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarna/openapi/klarna-customer-token-api-openapi.yml
- filename: klarna-hpp-api-openapi.yml
  format: yaml
  label: Klarna Hpp API
  slug: klarna-hpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarna/openapi/klarna-hpp-api-openapi.yml
- filename: klarna-merchant-urls-address-update-api-openapi.yml
  format: yaml
  label: Klarna Merchant Urls.address Update API
  slug: klarna-merchant-urls-address-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarna/openapi/klarna-merchant-urls-address-update-api-openapi.yml
- filename: klarna-merchant-urls-country-change-api-openapi.yml
  format: yaml
  label: Klarna Merchant Urls.country Change API
  slug: klarna-merchant-urls-country-change-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarna/openapi/klarna-merchant-urls-country-change-api-openapi.yml
- filename: klarna-merchant-urls-shipping-option-update-api-openapi.yml
  format: yaml
  label: Klarna Merchant Urls.shipping Option Update API
  slug: klarna-merchant-urls-shipping-option-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarna/openapi/klarna-merchant-urls-shipping-option-update-api-openapi.yml
- filename: klarna-merchant-urls-validation-api-openapi.yml
  format: yaml
  label: Klarna Merchant Urls.validation API
  slug: klarna-merchant-urls-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarna/openapi/klarna-merchant-urls-validation-api-openapi.yml
- filename: klarna-orders-api-openapi.yml
  format: yaml
  label: Klarna Orders API
  slug: klarna-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarna/openapi/klarna-orders-api-openapi.yml
- filename: klarna-payments-api-openapi.yml
  format: yaml
  label: Klarna Payments API
  slug: klarna-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarna/openapi/klarna-payments-api-openapi.yml
- filename: klarna-payouts-api-openapi.yml
  format: yaml
  label: Klarna Payouts API
  slug: klarna-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarna/openapi/klarna-payouts-api-openapi.yml
- filename: klarna-refunds-api-openapi.yml
  format: yaml
  label: Klarna Refunds API
  slug: klarna-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarna/openapi/klarna-refunds-api-openapi.yml
- filename: klarna-reports-api-openapi.yml
  format: yaml
  label: Klarna Reports API
  slug: klarna-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarna/openapi/klarna-reports-api-openapi.yml
- filename: klarna-transactions-api-openapi.yml
  format: yaml
  label: Klarna Transactions API
  slug: klarna-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarna/openapi/klarna-transactions-api-openapi.yml
- filename: klarna-merchant-card-api-openapi.yml
  format: yaml
  label: Klarna Merchant Card API
  slug: klarna-merchant-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarna/openapi/klarna-merchant-card-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper or other automated means to access the Site.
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
    llms_txt_url: https://www.klarna.com/llms.txt
    x-probed: https://www.klarna.com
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
name: Klarna
provenance_date: '2026-11-09'
provider_name: Klarna
provider_slug: klarna
slug: klarna-ai-preferences
source_date: '2026-11-09'
source_filename: klarna-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.klarna.com/us/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Klarna\naid: klarna\nurl: https://www.klarna.com/us/terms-of-use/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper or other automated means to access the Site.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.klarna.com/llms.txt\n  x-probed: https://www.klarna.com\n"
source_yaml_url: https://artifacts.apis.io/klarna/ai-preferences/klarna-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Klarna's own page on 2026-11-09.
synthetic: false
tags:
- Fintech
- Buy Now Pay Later
- Payments
- Cards
- Shopping
- Banking
- Checkout
- Order Management
- Settlement
- Open Banking
- PSD2
- Consumer Credit
- Sweden
- Agentic Commerce
- Consumer Finance
---
