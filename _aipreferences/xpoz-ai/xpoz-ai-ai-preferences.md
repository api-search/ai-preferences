---
api_specs:
- filename: xpoz-ai-account-api-openapi.yml
  format: yaml
  label: xpoz-ai Account API
  slug: xpoz-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-account-api-openapi.yml
- filename: xpoz-ai-billing-api-openapi.yml
  format: yaml
  label: xpoz-ai Billing API
  slug: xpoz-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-billing-api-openapi.yml
- filename: xpoz-ai-crawl-settings-api-openapi.yml
  format: yaml
  label: xpoz-ai Crawl Settings API
  slug: xpoz-ai-crawl-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-crawl-settings-api-openapi.yml
- filename: xpoz-ai-instagram-live-api-openapi.yml
  format: yaml
  label: xpoz-ai Instagram (live) API
  slug: xpoz-ai-instagram-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-instagram-live-api-openapi.yml
- filename: xpoz-ai-operations-api-openapi.yml
  format: yaml
  label: xpoz-ai Operations API
  slug: xpoz-ai-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-operations-api-openapi.yml
- filename: xpoz-ai-platform-api-openapi.yml
  format: yaml
  label: xpoz-ai Platform API
  slug: xpoz-ai-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-platform-api-openapi.yml
- filename: xpoz-ai-reddit-live-api-openapi.yml
  format: yaml
  label: xpoz-ai Reddit (live) API
  slug: xpoz-ai-reddit-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-reddit-live-api-openapi.yml
- filename: xpoz-ai-system-status-api-openapi.yml
  format: yaml
  label: xpoz-ai System Status API
  slug: xpoz-ai-system-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-system-status-api-openapi.yml
- filename: xpoz-ai-tiktok-live-api-openapi.yml
  format: yaml
  label: xpoz-ai TikTok (live) API
  slug: xpoz-ai-tiktok-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-tiktok-live-api-openapi.yml
- filename: xpoz-ai-twitter-live-api-openapi.yml
  format: yaml
  label: xpoz-ai Twitter (live) API
  slug: xpoz-ai-twitter-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xpoz-ai/openapi/xpoz-ai-twitter-live-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Circumvent rate limits, security protections, or access controls.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: an interface that enables Large Language Models (LLMs) to access XPOZ's proprietary data
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.xpoz.ai/llms.txt
    x-probed: https://www.xpoz.ai
  train_ai:
    stance: conditional
    text: Use the Service to build, train, or enhance a competing product or dataset.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: xpoz-ai
provenance_date: '2026-11-10'
provider_name: xpoz-ai
provider_slug: xpoz-ai
slug: xpoz-ai-ai-preferences
source_date: '2026-11-10'
source_filename: xpoz-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.xpoz.ai/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: xpoz-ai\naid: xpoz-ai\nurl: https://www.xpoz.ai/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Use the Service to build, train, or enhance a competing product or dataset.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: an interface that enables Large Language Models (LLMs) to access XPOZ's proprietary data\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Circumvent rate limits, security protections, or access controls.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.xpoz.ai/llms.txt\n  x-probed: https://www.xpoz.ai\n"
source_yaml_url: https://artifacts.apis.io/xpoz-ai/ai-preferences/xpoz-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from xpoz-ai's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Social Data
- Artificial Intelligence
- Monitoring
- Analytics
- SDK
---
