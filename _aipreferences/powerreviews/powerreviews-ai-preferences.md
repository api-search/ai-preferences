---
api_specs:
- filename: powerreviews-b2b-answer-api-openapi.yml
  format: yaml
  label: PowerReviews B2B Answer API
  slug: powerreviews-b2b-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-b2b-answer-api-openapi.yml
- filename: powerreviews-b2b-merchantresponse-api-openapi.yml
  format: yaml
  label: PowerReviews B2B MerchantResponse API
  slug: powerreviews-b2b-merchantresponse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-b2b-merchantresponse-api-openapi.yml
- filename: powerreviews-b2b-question-api-openapi.yml
  format: yaml
  label: PowerReviews B2B Question API
  slug: powerreviews-b2b-question-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-b2b-question-api-openapi.yml
- filename: powerreviews-b2b-write-a-review-api-openapi.yml
  format: yaml
  label: PowerReviews B2B Write a Review API
  slug: powerreviews-b2b-write-a-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-b2b-write-a-review-api-openapi.yml
- filename: powerreviews-configuration-api-openapi.yml
  format: yaml
  label: PowerReviews Configuration API
  slug: powerreviews-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-configuration-api-openapi.yml
- filename: powerreviews-q-a-api-openapi.yml
  format: yaml
  label: PowerReviews Q&A API
  slug: powerreviews-q-a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-q-a-api-openapi.yml
- filename: powerreviews-reviews-api-openapi.yml
  format: yaml
  label: PowerReviews Reviews API
  slug: powerreviews-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-reviews-api-openapi.yml
- filename: powerreviews-snippets-api-openapi.yml
  format: yaml
  label: PowerReviews Snippets API
  slug: powerreviews-snippets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/powerreviews/openapi/powerreviews-snippets-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, other automatic device or manual process to monitor or copy web pages of the Site or for any other unauthorized purpose without our prior expressed written permission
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
    llms_txt_url: null
    x-probed: https://www.powerreviews.com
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
name: PowerReviews
provenance_date: '2026-11-10'
provider_name: PowerReviews
provider_slug: powerreviews
slug: powerreviews-ai-preferences
source_date: '2026-11-10'
source_filename: powerreviews-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.powerreviews.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PowerReviews\naid: powerreviews\nurl: https://www.powerreviews.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use any robot, spider, other automatic device or manual process to monitor or copy web pages of the Site\n    or for any other unauthorized purpose without our prior expressed written permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.powerreviews.com\n"
source_yaml_url: https://artifacts.apis.io/powerreviews/ai-preferences/powerreviews-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from PowerReviews's own page on 2026-11-10.
synthetic: false
tags:
- E-Commerce
- Ratings and Reviews
- User Generated Content
- Retail
- Marketing
- Syndication
- Questions and Answers
- Product Data
---
