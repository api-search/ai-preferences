---
api_specs:
- filename: bundle-social-analytics-api-openapi.yml
  format: yaml
  label: bundle.social Analytics API
  slug: bundle-social-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bundle-social/openapi/bundle-social-analytics-api-openapi.yml
- filename: bundle-social-app-api-openapi.yml
  format: yaml
  label: bundle.social App API
  slug: bundle-social-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bundle-social/openapi/bundle-social-app-api-openapi.yml
- filename: bundle-social-automation-api-openapi.yml
  format: yaml
  label: bundle.social Automation API
  slug: bundle-social-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bundle-social/openapi/bundle-social-automation-api-openapi.yml
- filename: bundle-social-comment-api-openapi.yml
  format: yaml
  label: bundle.social Comment API
  slug: bundle-social-comment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bundle-social/openapi/bundle-social-comment-api-openapi.yml
- filename: bundle-social-conversation-api-openapi.yml
  format: yaml
  label: bundle.social Conversation API
  slug: bundle-social-conversation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bundle-social/openapi/bundle-social-conversation-api-openapi.yml
- filename: bundle-social-credit-api-openapi.yml
  format: yaml
  label: bundle.social Credit API
  slug: bundle-social-credit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bundle-social/openapi/bundle-social-credit-api-openapi.yml
- filename: bundle-social-misc-api-openapi.yml
  format: yaml
  label: bundle.social Misc API
  slug: bundle-social-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bundle-social/openapi/bundle-social-misc-api-openapi.yml
- filename: bundle-social-organization-api-openapi.yml
  format: yaml
  label: bundle.social Organization API
  slug: bundle-social-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bundle-social/openapi/bundle-social-organization-api-openapi.yml
- filename: bundle-social-post-api-openapi.yml
  format: yaml
  label: bundle.social Post API
  slug: bundle-social-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bundle-social/openapi/bundle-social-post-api-openapi.yml
- filename: bundle-social-postcsv-api-openapi.yml
  format: yaml
  label: bundle.social Post CSV API
  slug: bundle-social-postcsv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bundle-social/openapi/bundle-social-postcsv-api-openapi.yml
- filename: bundle-social-postimport-api-openapi.yml
  format: yaml
  label: bundle.social Post Import API
  slug: bundle-social-postimport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bundle-social/openapi/bundle-social-postimport-api-openapi.yml
- filename: bundle-social-socialaccount-api-openapi.yml
  format: yaml
  label: bundle.social Social Account API
  slug: bundle-social-socialaccount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bundle-social/openapi/bundle-social-socialaccount-api-openapi.yml
- filename: bundle-social-team-api-openapi.yml
  format: yaml
  label: bundle.social Team API
  slug: bundle-social-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bundle-social/openapi/bundle-social-team-api-openapi.yml
- filename: bundle-social-upload-api-openapi.yml
  format: yaml
  label: bundle.social Upload API
  slug: bundle-social-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bundle-social/openapi/bundle-social-upload-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You must not attempt to bypass limits, abuse the API, overload the Service, scrape the Service, or use the Service in a way that harms stability, security, third-party platforms, or other customers.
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
    llms_txt_url: https://bundle.social/llms.txt
    x-probed: https://bundle.social
  train_ai:
    stance: prohibited
    text: We do not use customer content, uploaded media, social account data, or OAuth data to train third-party AI models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: bundle.social
provenance_date: '2026-11-09'
provider_name: bundle.social
provider_slug: bundle-social
slug: bundle-social-ai-preferences
source_date: '2026-11-09'
source_filename: bundle-social-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bundle.social/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: bundle.social\naid: bundle-social\nurl: https://bundle.social/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use customer content, uploaded media, social account data, or OAuth data to train third-party\n    AI models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You must not attempt to bypass limits, abuse the API, overload the Service, scrape the Service, or use the\n    Service in a way that harms stability, security, third-party\
  \ platforms, or other customers.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bundle.social/llms.txt\n  x-probed: https://bundle.social\n"
source_yaml_url: https://artifacts.apis.io/bundle-social/ai-preferences/bundle-social-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from bundle.social's own page on 2026-11-09.
synthetic: false
tags:
- Social
- Media
- Integration
- Unlimited
- Automation
---
