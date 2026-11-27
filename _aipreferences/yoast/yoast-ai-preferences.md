---
api_specs:
- filename: yoast-pages-api-openapi.yml
  format: yaml
  label: Yoast Pages API
  slug: yoast-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-pages-api-openapi.yml
- filename: yoast-posts-api-openapi.yml
  format: yaml
  label: Yoast Posts API
  slug: yoast-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-posts-api-openapi.yml
- filename: yoast-seo-head-api-openapi.yml
  format: yaml
  label: Yoast SEO Head API
  slug: yoast-seo-head-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-seo-head-api-openapi.yml
- filename: yoast-abilities-api-openapi.yml
  format: yaml
  label: Yoast SEO Abilities API
  slug: yoast-abilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-abilities-api-openapi.yml
- filename: yoast-provisioning-account-api-openapi.yml
  format: yaml
  label: Yoast Provisioning Account API
  slug: yoast-provisioning-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-provisioning-account-api-openapi.yml
- filename: yoast-provisioning-downloads-api-openapi.yml
  format: yaml
  label: Yoast Provisioning Downloads API
  slug: yoast-provisioning-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-provisioning-downloads-api-openapi.yml
- filename: yoast-provisioning-users-api-openapi.yml
  format: yaml
  label: Yoast Provisioning Users API
  slug: yoast-provisioning-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-provisioning-users-api-openapi.yml
- filename: yoast-schema-aggregator-api-openapi.yml
  format: yaml
  label: Yoast Schema Aggregator API
  slug: yoast-schema-aggregator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-schema-aggregator-api-openapi.yml
- filename: yoast-subscription-provisioning-api-openapi.yml
  format: yaml
  label: Yoast Subscription Provisioning API
  slug: yoast-subscription-provisioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yoast/openapi/yoast-subscription-provisioning-api-openapi.yml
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
    stance: allowed
    text: If you utilize our AI title and description generator tool or any other AI-enabled product or service (collectively, the “AI Services”) offered by Yoast
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://yoast.com/llms.txt
    x-probed: https://yoast.com
  train_ai:
    stance: allowed
    text: You give Yoast the right to use your AI Input and AI Output to market and improve our products and AI Services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Yoast
provenance_date: '2026-11-10'
provider_name: Yoast
provider_slug: yoast
slug: yoast-ai-preferences
source_date: '2026-11-10'
source_filename: yoast-ai-preferences.yml
source_heading: AI Preferences
source_page: https://yoast.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Yoast\naid: yoast\nurl: https://yoast.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: You give Yoast the right to use your AI Input and AI Output to market and improve our products and AI Services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: If you utilize our AI title and description generator tool or any other AI-enabled product or service (collectively,\n    the “AI Services”) offered by Yoast\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://yoast.com/llms.txt\n  x-probed: https://yoast.com\n"
source_yaml_url: https://artifacts.apis.io/yoast/ai-preferences/yoast-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Yoast's own page on 2026-11-10.
synthetic: false
tags:
- SEO
- WordPress
- Content Optimization
- Schema
- Metadata
- Structured Data
- Content Analysis
- Agent Readiness
- Plugins
---
