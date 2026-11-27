---
api_specs:
- filename: checkoutpage-com-account-api-openapi.yml
  format: yaml
  label: Checkout Page Account API
  slug: checkoutpage-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-account-api-openapi.yml
- filename: checkoutpage-com-checkout-pages-api-openapi.yml
  format: yaml
  label: Checkout Page Checkout Pages API
  slug: checkoutpage-com-checkout-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-checkout-pages-api-openapi.yml
- filename: checkoutpage-com-coupons-api-openapi.yml
  format: yaml
  label: Checkout Page Coupons API
  slug: checkoutpage-com-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-coupons-api-openapi.yml
- filename: checkoutpage-com-customers-api-openapi.yml
  format: yaml
  label: Checkout Page Customers API
  slug: checkoutpage-com-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-customers-api-openapi.yml
- filename: checkoutpage-com-events-api-openapi.yml
  format: yaml
  label: Checkout Page Events API
  slug: checkoutpage-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-events-api-openapi.yml
- filename: checkoutpage-com-files-api-openapi.yml
  format: yaml
  label: Checkout Page Files API
  slug: checkoutpage-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-files-api-openapi.yml
- filename: checkoutpage-com-forms-api-openapi.yml
  format: yaml
  label: Checkout Page Forms API
  slug: checkoutpage-com-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-forms-api-openapi.yml
- filename: checkoutpage-com-invoices-api-openapi.yml
  format: yaml
  label: Checkout Page Invoices API
  slug: checkoutpage-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-invoices-api-openapi.yml
- filename: checkoutpage-com-payments-api-openapi.yml
  format: yaml
  label: Checkout Page Payments API
  slug: checkoutpage-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-payments-api-openapi.yml
- filename: checkoutpage-com-products-api-openapi.yml
  format: yaml
  label: Checkout Page Products API
  slug: checkoutpage-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-products-api-openapi.yml
- filename: checkoutpage-com-subscription-payments-api-openapi.yml
  format: yaml
  label: Checkout Page Subscription Payments API
  slug: checkoutpage-com-subscription-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-subscription-payments-api-openapi.yml
- filename: checkoutpage-com-subscriptions-api-openapi.yml
  format: yaml
  label: Checkout Page Subscriptions API
  slug: checkoutpage-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-subscriptions-api-openapi.yml
- filename: checkoutpage-com-tax-rates-api-openapi.yml
  format: yaml
  label: Checkout Page Tax Rates API
  slug: checkoutpage-com-tax-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-tax-rates-api-openapi.yml
- filename: checkoutpage-com-themes-api-openapi.yml
  format: yaml
  label: Checkout Page Themes API
  slug: checkoutpage-com-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-themes-api-openapi.yml
- filename: checkoutpage-com-webhooks-api-openapi.yml
  format: yaml
  label: Checkout Page Webhooks API
  slug: checkoutpage-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkoutpage-com/openapi/checkoutpage-com-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, website search/retrieval application, or other automated device, process or means to access, retrieve or index any portion of the Service;
  agent_onboarding:
    stance: prohibited
    text: create user accounts by automated means or under false or fraudulent pretenses;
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
    llms_txt_url: https://checkoutpage.com/llms.txt
    x-probed: https://checkoutpage.com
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
name: Checkout Page
provenance_date: '2026-11-09'
provider_name: Checkout Page
provider_slug: checkoutpage-com
slug: checkoutpage-com-ai-preferences
source_date: '2026-11-09'
source_filename: checkoutpage-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://checkoutpage.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Checkout Page\naid: checkoutpage-com\nurl: https://checkoutpage.com/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: create user accounts by automated means or under false or fraudulent pretenses;\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, website search/retrieval application, or other automated device, process or means\n    to access, retrieve or index any portion of the Service;\nagent_purchases:\n \
  \ stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://checkoutpage.com/llms.txt\n  x-probed: https://checkoutpage.com\n"
source_yaml_url: https://artifacts.apis.io/checkoutpage-com/ai-preferences/checkoutpage-com-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Checkout Page's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Payments
- Checkout
- Stripe
- No-Code
- E-Commerce
- Subscription
- Event Ticketing
---
