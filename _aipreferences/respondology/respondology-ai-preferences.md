---
api_specs:
- filename: respondology-comment-results-api-openapi.yml
  format: yaml
  label: Respondology Comment Results API
  slug: respondology-comment-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respondology/openapi/respondology-comment-results-api-openapi.yml
- filename: respondology-comments-api-openapi.yml
  format: yaml
  label: Respondology Comments API
  slug: respondology-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respondology/openapi/respondology-comments-api-openapi.yml
- filename: respondology-moderation-reasons-api-openapi.yml
  format: yaml
  label: Respondology Moderation Reasons API
  slug: respondology-moderation-reasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respondology/openapi/respondology-moderation-reasons-api-openapi.yml
- filename: respondology-post-results-api-openapi.yml
  format: yaml
  label: Respondology Post Results API
  slug: respondology-post-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respondology/openapi/respondology-post-results-api-openapi.yml
- filename: respondology-posts-api-openapi.yml
  format: yaml
  label: Respondology Posts API
  slug: respondology-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/respondology/openapi/respondology-posts-api-openapi.yml
claim_count: 3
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
    stance: conditional
    text: Customer Content may be processed by third-party AI vendors solely as necessary to deliver the software’s functionality
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://respondology.com
  train_ai:
    stance: prohibited
    text: Respondology shall not use, cause to be used, or allow any subprocessor, third-party service provider, or other vendor to use Customer Content to train or fine-tune large language models (LLMs) or other artificial intelligence systems.
  train_genai:
    stance: prohibited
    text: Respondology shall not use, cause to be used, or allow any subprocessor, third-party service provider, or other vendor to use Customer Content to train or fine-tune large language models (LLMs)
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Respondology
provenance_date: '2026-11-10'
provider_name: Respondology
provider_slug: respondology
slug: respondology-ai-preferences
source_date: '2026-11-10'
source_filename: respondology-ai-preferences.yml
source_heading: AI Preferences
source_page: https://respondology.com/software-as-a-service-agreement/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Respondology\naid: respondology\nurl: https://respondology.com/software-as-a-service-agreement/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Respondology shall not use, cause to be used, or allow any subprocessor, third-party service provider, or\n    other vendor to use Customer Content to train or fine-tune large language models (LLMs) or other artificial\n    intelligence systems.\ntrain_genai:\n  stance: prohibited\n  text: Respondology shall not use, cause to be used, or allow any subprocessor, third-party service provider, or\n    other vendor to use Customer Content to train\
  \ or fine-tune large language models (LLMs)\nai_use:\n  stance: conditional\n  text: Customer Content may be processed by third-party AI vendors solely as necessary to deliver the software’s\n    functionality\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://respondology.com\n"
source_yaml_url: https://artifacts.apis.io/respondology/ai-preferences/respondology-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Respondology's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Content Moderation
- Social Media
- Comment Moderation
- Trust and Safety
- Artificial Intelligence
- Brand Protection
- Social Listening
- Webhook
- Marketing
---
