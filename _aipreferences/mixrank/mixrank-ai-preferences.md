---
api_specs:
- filename: mixrank-account-api-openapi.yml
  format: yaml
  label: MixRank Account API
  slug: mixrank-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-account-api-openapi.yml
- filename: mixrank-audience-segments-api-openapi.yml
  format: yaml
  label: MixRank Audience Segments API
  slug: mixrank-audience-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-audience-segments-api-openapi.yml
- filename: mixrank-companies-api-openapi.yml
  format: yaml
  label: MixRank Companies API
  slug: mixrank-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-companies-api-openapi.yml
- filename: mixrank-email-api-openapi.yml
  format: yaml
  label: MixRank Email API
  slug: mixrank-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-email-api-openapi.yml
- filename: mixrank-ios-app-privacy-api-openapi.yml
  format: yaml
  label: MixRank iOS App Privacy API
  slug: mixrank-ios-app-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-ios-app-privacy-api-openapi.yml
- filename: mixrank-ios-apps-api-openapi.yml
  format: yaml
  label: MixRank iOS Apps API
  slug: mixrank-ios-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-ios-apps-api-openapi.yml
- filename: mixrank-ios-developers-api-openapi.yml
  format: yaml
  label: MixRank iOS Developers API
  slug: mixrank-ios-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-ios-developers-api-openapi.yml
- filename: mixrank-ios-rankings-api-openapi.yml
  format: yaml
  label: MixRank iOS Rankings API
  slug: mixrank-ios-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-ios-rankings-api-openapi.yml
- filename: mixrank-ios-sdks-api-openapi.yml
  format: yaml
  label: MixRank iOS SDKs API
  slug: mixrank-ios-sdks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-ios-sdks-api-openapi.yml
- filename: mixrank-people-api-openapi.yml
  format: yaml
  label: MixRank People API
  slug: mixrank-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-people-api-openapi.yml
- filename: mixrank-play-store-apps-api-openapi.yml
  format: yaml
  label: MixRank Play Store Apps API
  slug: mixrank-play-store-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-play-store-apps-api-openapi.yml
- filename: mixrank-play-store-developers-api-openapi.yml
  format: yaml
  label: MixRank Play Store Developers API
  slug: mixrank-play-store-developers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-play-store-developers-api-openapi.yml
- filename: mixrank-play-store-rankings-api-openapi.yml
  format: yaml
  label: MixRank Play Store Rankings API
  slug: mixrank-play-store-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-play-store-rankings-api-openapi.yml
- filename: mixrank-play-store-sdks-api-openapi.yml
  format: yaml
  label: MixRank Play Store SDKs API
  slug: mixrank-play-store-sdks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-play-store-sdks-api-openapi.yml
- filename: mixrank-web-tags-api-openapi.yml
  format: yaml
  label: MixRank Web Tags API
  slug: mixrank-web-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-web-tags-api-openapi.yml
- filename: mixrank-websites-api-openapi.yml
  format: yaml
  label: MixRank Websites API
  slug: mixrank-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mixrank/openapi/mixrank-websites-api-openapi.yml
claim_count: 2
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
    llms_txt_url: https://mixrank.com/llms.txt
    x-probed: https://mixrank.com
  train_ai:
    stance: conditional
    text: Licensee may use MixRank Data to train, fine-tune, or develop machine learning or artificial intelligence models solely to provide Licensee's own products and services.
  train_genai:
    stance: conditional
    text: Licensee shall not use MixRank Data to train or develop a general-purpose or foundation model unless expressly authorized in a MixRank Platform Subscription Order Form.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: MixRank
provenance_date: '2026-11-10'
provider_name: MixRank
provider_slug: mixrank
slug: mixrank-ai-preferences
source_date: '2026-11-10'
source_filename: mixrank-ai-preferences.yml
source_heading: AI Preferences
source_page: https://mixrank.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MixRank\naid: mixrank\nurl: https://mixrank.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Licensee may use MixRank Data to train, fine-tune, or develop machine learning or artificial intelligence\n    models solely to provide Licensee's own products and services.\ntrain_genai:\n  stance: conditional\n  text: Licensee shall not use MixRank Data to train or develop a general-purpose or foundation model unless expressly\n    authorized in a MixRank Platform Subscription Order Form.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://mixrank.com/llms.txt\n  x-probed: https://mixrank.com\n"
source_yaml_url: https://artifacts.apis.io/mixrank/ai-preferences/mixrank-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from MixRank's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data
- Technographics
- Firmographics
- People Data
- Mobile App
- SDK Intelligence
- App Store
- Web Technology
- Sales Intelligence
- Data Enrichment
---
