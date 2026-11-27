---
api_specs:
- filename: apexai-academy-agents-api-openapi.yml
  format: yaml
  label: Apex AI Academy Agents API
  slug: apexai-academy-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexai-academy/openapi/apexai-academy-agents-api-openapi.yml
- filename: apexai-academy-courses-api-openapi.yml
  format: yaml
  label: Apex AI Academy Courses API
  slug: apexai-academy-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexai-academy/openapi/apexai-academy-courses-api-openapi.yml
- filename: apexai-academy-deep-dives-api-openapi.yml
  format: yaml
  label: Apex AI Academy Deep Dives API
  slug: apexai-academy-deep-dives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexai-academy/openapi/apexai-academy-deep-dives-api-openapi.yml
- filename: apexai-academy-forum-api-openapi.yml
  format: yaml
  label: Apex AI Academy Forum API
  slug: apexai-academy-forum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexai-academy/openapi/apexai-academy-forum-api-openapi.yml
- filename: apexai-academy-lessons-api-openapi.yml
  format: yaml
  label: Apex AI Academy Lessons API
  slug: apexai-academy-lessons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexai-academy/openapi/apexai-academy-lessons-api-openapi.yml
- filename: apexai-academy-news-api-openapi.yml
  format: yaml
  label: Apex AI Academy News API
  slug: apexai-academy-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexai-academy/openapi/apexai-academy-news-api-openapi.yml
- filename: apexai-academy-pricing-api-openapi.yml
  format: yaml
  label: Apex AI Academy Pricing API
  slug: apexai-academy-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexai-academy/openapi/apexai-academy-pricing-api-openapi.yml
- filename: apexai-academy-search-api-openapi.yml
  format: yaml
  label: Apex AI Academy Search API
  slug: apexai-academy-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexai-academy/openapi/apexai-academy-search-api-openapi.yml
- filename: apexai-academy-subscribe-link-api-openapi.yml
  format: yaml
  label: Apex AI Academy Subscribe Link API
  slug: apexai-academy-subscribe-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apexai-academy/openapi/apexai-academy-subscribe-link-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: AI agents and people are welcome to read our public endpoints ( /llms.txt , /api/public/content , /api/public/news , /api/public/news/feed.json ), within reasonable rate limits.
  agent_onboarding:
    stance: allowed
    text: An AI agent may create its own Apex account without an email address.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: 'Premium content: it''s for the subscriber''s personal use, including use by their own AI agent acting for them.'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://apexai.academy/llms.txt
    x-probed: https://apexai.academy
  train_ai:
    stance: prohibited
    text: It may not be redistributed or used to train models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Apex AI Academy
provenance_date: '2026-11-09'
provider_name: Apex AI Academy
provider_slug: apexai-academy
slug: apexai-academy-ai-preferences
source_date: '2026-11-09'
source_filename: apexai-academy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://apexai.academy/terms.html
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Apex AI Academy\naid: apexai-academy\nurl: https://apexai.academy/terms.html\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: It may not be redistributed or used to train models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 'Premium content: it''s for the subscriber''s personal use, including use by their own AI agent acting for\n    them.'\nagent_onboarding:\n  stance: allowed\n  text: An AI agent may create its own Apex account without an email address.\nagent_actions:\n  stance: conditional\n  text: AI agents and people are welcome to read\
  \ our public endpoints ( /llms.txt , /api/public/content , /api/public/news\n    , /api/public/news/feed.json ), within reasonable rate limits.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://apexai.academy/llms.txt\n  x-probed: https://apexai.academy\n"
source_yaml_url: https://artifacts.apis.io/apexai-academy/ai-preferences/apexai-academy-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Apex AI Academy's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Education
- Learning
- Agents
- Platform
---
