---
api_specs:
- filename: paragraph-analytics-api-openapi.yml
  format: yaml
  label: Paragraph Analytics API
  slug: paragraph-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paragraph/openapi/paragraph-analytics-api-openapi.yml
- filename: paragraph-auth-api-openapi.yml
  format: yaml
  label: Paragraph Auth API
  slug: paragraph-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paragraph/openapi/paragraph-auth-api-openapi.yml
- filename: paragraph-coins-api-openapi.yml
  format: yaml
  label: Paragraph Coins API
  slug: paragraph-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paragraph/openapi/paragraph-coins-api-openapi.yml
- filename: paragraph-discover-api-openapi.yml
  format: yaml
  label: Paragraph Discover API
  slug: paragraph-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paragraph/openapi/paragraph-discover-api-openapi.yml
- filename: paragraph-emails-api-openapi.yml
  format: yaml
  label: Paragraph Emails API
  slug: paragraph-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paragraph/openapi/paragraph-emails-api-openapi.yml
- filename: paragraph-me-api-openapi.yml
  format: yaml
  label: Paragraph Me API
  slug: paragraph-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paragraph/openapi/paragraph-me-api-openapi.yml
- filename: paragraph-posts-api-openapi.yml
  format: yaml
  label: Paragraph Posts API
  slug: paragraph-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paragraph/openapi/paragraph-posts-api-openapi.yml
- filename: paragraph-publications-api-openapi.yml
  format: yaml
  label: Paragraph Publications API
  slug: paragraph-publications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paragraph/openapi/paragraph-publications-api-openapi.yml
- filename: paragraph-subscribers-api-openapi.yml
  format: yaml
  label: Paragraph Subscribers API
  slug: paragraph-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paragraph/openapi/paragraph-subscribers-api-openapi.yml
- filename: paragraph-users-api-openapi.yml
  format: yaml
  label: Paragraph Users API
  slug: paragraph-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paragraph/openapi/paragraph-users-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: scrape or copy substantial portions of the Services or other customers' content, except through an authorized API or with permission;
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
    llms_txt_url: https://paragraph.com/llms.txt
    x-probed: https://paragraph.com
  train_ai:
    stance: conditional
    text: use the Services to develop or train a competing AI model or service through automated extraction of outputs or other service data.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Paragraph
provenance_date: '2026-11-10'
provider_name: Paragraph
provider_slug: paragraph
slug: paragraph-ai-preferences
source_date: '2026-11-10'
source_filename: paragraph-ai-preferences.yml
source_heading: AI Preferences
source_page: https://paragraph.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Paragraph\naid: paragraph\nurl: https://paragraph.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: use the Services to develop or train a competing AI model or service through automated extraction of outputs\n    or other service data.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: scrape or copy substantial portions of the Services or other customers' content, except through an authorized\n    API or with permission;\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://paragraph.com/llms.txt\n  x-probed: https://paragraph.com\n"
source_yaml_url: https://artifacts.apis.io/paragraph/ai-preferences/paragraph-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Paragraph's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Publishing
- Newsletters
- Web3
- Content
- Blogging
- Creator Economy
---
