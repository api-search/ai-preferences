---
api_specs:
- filename: triple-whale-api-keys-api-openapi.yml
  format: yaml
  label: Triple Whale API Keys API
  slug: triple-whale-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triple-whale/openapi/triple-whale-api-keys-api-openapi.yml
- filename: triple-whale-compliance-api-openapi.yml
  format: yaml
  label: Triple Whale Compliance API
  slug: triple-whale-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triple-whale/openapi/triple-whale-compliance-api-openapi.yml
- filename: triple-whale-data-in-api-openapi.yml
  format: yaml
  label: Triple Whale Data In API
  slug: triple-whale-data-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triple-whale/openapi/triple-whale-data-in-api-openapi.yml
- filename: triple-whale-data-out-api-openapi.yml
  format: yaml
  label: Triple Whale Data Out API
  slug: triple-whale-data-out-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triple-whale/openapi/triple-whale-data-out-api-openapi.yml
- filename: triple-whale-bi-api-openapi.yml
  format: yaml
  label: Triple Whale Bi API
  slug: triple-whale-bi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triple-whale/openapi/triple-whale-bi-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (c) engaging in any automated or non-automated “scraping” on the Site
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Triple Whale may, through the Site, provide access to certain algorithms and tools that are trained on data sets and can generate text, images, video, sound or other outputs in response to user-generated prompts
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.triplewhale.com/llms.txt
    x-probed: https://www.triplewhale.com
  train_ai:
    stance: allowed
    text: training machine learning algorithms
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Triple Whale
provenance_date: '2026-11-10'
provider_name: Triple Whale
provider_slug: triple-whale
slug: triple-whale-ai-preferences
source_date: '2026-11-10'
source_filename: triple-whale-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.triplewhale.com/pages/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Triple Whale\naid: triple-whale\nurl: https://www.triplewhale.com/pages/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: training machine learning algorithms\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Triple Whale may, through the Site, provide access to certain algorithms and tools that are trained on data\n    sets and can generate text, images, video, sound or other outputs in response to user-generated prompts\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (c) engaging in any\
  \ automated or non-automated “scraping” on the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.triplewhale.com/llms.txt\n  x-probed: https://www.triplewhale.com\n"
source_yaml_url: https://artifacts.apis.io/triple-whale/ai-preferences/triple-whale-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Triple Whale's own page on 2026-11-10.
synthetic: false
tags:
- E-Commerce
- Analytics
- Attribution
- Shopify
- Pixel Tracking
- ROAS
- Direct to Consumer
- Marketing
---
