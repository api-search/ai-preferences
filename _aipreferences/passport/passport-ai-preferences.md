---
api_specs:
- filename: passport-cart-api-openapi.yml
  format: yaml
  label: Passport Cart API
  slug: passport-cart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-cart-api-openapi.yml
- filename: passport-order-api-openapi.yml
  format: yaml
  label: Passport Order API
  slug: passport-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-order-api-openapi.yml
- filename: passport-product-price-api-openapi.yml
  format: yaml
  label: Passport Product Price API
  slug: passport-product-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-product-price-api-openapi.yml
- filename: passport-rate-api-openapi.yml
  format: yaml
  label: Passport Rate API
  slug: passport-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-rate-api-openapi.yml
- filename: passport-ship-api-openapi.yml
  format: yaml
  label: Passport Ship API
  slug: passport-ship-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-ship-api-openapi.yml
- filename: passport-tax-and-duty-api-openapi.yml
  format: yaml
  label: Passport Tax And Duty API
  slug: passport-tax-and-duty-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-tax-and-duty-api-openapi.yml
- filename: passport-void-api-openapi.yml
  format: yaml
  label: Passport Void API
  slug: passport-void-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-void-api-openapi.yml
- filename: passport-health-check-api-openapi.yml
  format: yaml
  label: Passport Health Check API
  slug: passport-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passport/openapi/passport-health-check-api-openapi.yml
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the Site, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases through the Site.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://passportglobal.com
  train_ai:
    stance: allowed
    text: Session logs are retained indefinitely following the completion of your session and may be used for AI Services training.
  train_genai:
    stance: allowed
    text: Session logs are retained indefinitely following the completion of your session and may be used for AI Services training.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Passport
provenance_date: '2026-11-10'
provider_name: Passport
provider_slug: passport
slug: passport-ai-preferences
source_date: '2026-11-10'
source_filename: passport-ai-preferences.yml
source_heading: AI Preferences
source_page: https://passportglobal.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Passport\naid: passport\nurl: https://passportglobal.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: Session logs are retained indefinitely following the completion of your session and may be used for AI Services\n    training.\ntrain_genai:\n  stance: allowed\n  text: Session logs are retained indefinitely following the completion of your session and may be used for AI Services\n    training.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n \
  \ stance: prohibited\n  text: Engage in any automated use of the Site, such as using scripts to send comments or messages, or using any\n    data mining, robots, or similar data gathering and extraction tools.\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases through the Site.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://passportglobal.com\n"
source_yaml_url: https://artifacts.apis.io/passport/ai-preferences/passport-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 5 quoted statements, read from Passport's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Shipping
- Logistics
- Cross-border eCommerce
- International Shipping
- Customs Compliance
- Landed Cost
- duties-and-taxes
- Parcel Delivery
- E-Commerce
- Merchant of Record
- Trade Compliance
---
