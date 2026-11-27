---
api_specs:
- filename: trend-ai-api-openapi.yml
  format: yaml
  label: Trend AI API
  slug: trend-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-ai-api-openapi.yml
- filename: trend-auth-api-openapi.yml
  format: yaml
  label: Trend Auth API
  slug: trend-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-auth-api-openapi.yml
- filename: trend-basic-authentication-ai-api-openapi.yml
  format: yaml
  label: Trend Basic Authentication (AI) API
  slug: trend-basic-authentication-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-basic-authentication-ai-api-openapi.yml
- filename: trend-brand-admin-api-openapi.yml
  format: yaml
  label: Trend Brand Admin API
  slug: trend-brand-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-brand-admin-api-openapi.yml
- filename: trend-brand-api-openapi.yml
  format: yaml
  label: Trend Brand API
  slug: trend-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-brand-api-openapi.yml
- filename: trend-brand-authentication-api-openapi.yml
  format: yaml
  label: Trend Brand Authentication API
  slug: trend-brand-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-brand-authentication-api-openapi.yml
- filename: trend-campaign-api-openapi.yml
  format: yaml
  label: Trend Campaign API
  slug: trend-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-campaign-api-openapi.yml
- filename: trend-content-api-openapi.yml
  format: yaml
  label: Trend Content API
  slug: trend-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-content-api-openapi.yml
- filename: trend-creator-api-openapi.yml
  format: yaml
  label: Trend Creator API
  slug: trend-creator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-creator-api-openapi.yml
- filename: trend-creator-authentication-api-openapi.yml
  format: yaml
  label: Trend Creator Authentication API
  slug: trend-creator-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-creator-authentication-api-openapi.yml
- filename: trend-creator-portfolio-api-openapi.yml
  format: yaml
  label: Trend Creator Portfolio API
  slug: trend-creator-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-creator-portfolio-api-openapi.yml
- filename: trend-creator-profiles-api-openapi.yml
  format: yaml
  label: Trend Creator Profiles API
  slug: trend-creator-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-creator-profiles-api-openapi.yml
- filename: trend-health-check-api-openapi.yml
  format: yaml
  label: Trend Health Check API
  slug: trend-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-health-check-api-openapi.yml
- filename: trend-message-api-openapi.yml
  format: yaml
  label: Trend Message API
  slug: trend-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-message-api-openapi.yml
- filename: trend-metrics-api-openapi.yml
  format: yaml
  label: Trend Metrics API
  slug: trend-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-metrics-api-openapi.yml
- filename: trend-partnership-api-openapi.yml
  format: yaml
  label: Trend Partnership API
  slug: trend-partnership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-partnership-api-openapi.yml
- filename: trend-payment-api-openapi.yml
  format: yaml
  label: Trend Payment API
  slug: trend-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-payment-api-openapi.yml
- filename: trend-review-api-openapi.yml
  format: yaml
  label: Trend Review API
  slug: trend-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-review-api-openapi.yml
- filename: trend-shipment-api-openapi.yml
  format: yaml
  label: Trend Shipment API
  slug: trend-shipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-shipment-api-openapi.yml
- filename: trend-upload-api-openapi.yml
  format: yaml
  label: Trend Upload API
  slug: trend-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trend/openapi/trend-upload-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any spider, robot, retrieval application, or any other device to retrieve any portion of the Services
  agent_onboarding:
    stance: prohibited
    text: create user accounts by automated means or under fraudulent or false pretenses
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
    llms_txt_url: null
    x-probed: https://trend.io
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
name: Trend
provenance_date: '2026-11-10'
provider_name: Trend
provider_slug: trend
slug: trend-ai-preferences
source_date: '2026-11-10'
source_filename: trend-ai-preferences.yml
source_heading: AI Preferences
source_page: https://soona.co/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Trend\naid: trend\nurl: https://soona.co/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: create user accounts by automated means or under fraudulent or false pretenses\nagent_actions:\n  stance: prohibited\n  text: use any spider, robot, retrieval application, or any other device to retrieve any portion of the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://trend.io\n"
source_yaml_url: https://artifacts.apis.io/trend/ai-preferences/trend-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Trend's own page on 2026-11-10.
synthetic: false
tags:
- Company
- User Generated Content
- Creator Economy
- Content Marketing
- Video Production
- Photography
- Marketing
- E-Commerce
- Creator Marketplace
- Influencer Marketing
- AI Image Generation
- Payments
---
