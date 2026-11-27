---
api_specs:
- filename: postonce-accounts-api-openapi.yml
  format: yaml
  label: PostOnce Accounts API
  slug: postonce-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postonce/openapi/postonce-accounts-api-openapi.yml
- filename: postonce-drafts-api-openapi.yml
  format: yaml
  label: PostOnce Drafts API
  slug: postonce-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postonce/openapi/postonce-drafts-api-openapi.yml
- filename: postonce-media-api-openapi.yml
  format: yaml
  label: PostOnce Media API
  slug: postonce-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postonce/openapi/postonce-media-api-openapi.yml
- filename: postonce-posts-api-openapi.yml
  format: yaml
  label: PostOnce Posts API
  slug: postonce-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postonce/openapi/postonce-posts-api-openapi.yml
- filename: postonce-workflows-api-openapi.yml
  format: yaml
  label: PostOnce Workflows API
  slug: postonce-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postonce/openapi/postonce-workflows-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: When you connect PostOnce to ChatGPT, another AI assistant, an MCP client, or another external client, requests sent through that authenticated connection are treated as instructions from you or an authorized user of your account.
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
    llms_txt_url: https://postonce.to/llms.txt
    x-probed: https://postonce.to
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
name: PostOnce
provenance_date: '2026-11-10'
provider_name: PostOnce
provider_slug: postonce
slug: postonce-ai-preferences
source_date: '2026-11-10'
source_filename: postonce-ai-preferences.yml
source_heading: AI Preferences
source_page: https://postonce.to/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PostOnce\naid: postonce\nurl: https://postonce.to/tos\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: When you connect PostOnce to ChatGPT, another AI assistant, an MCP client, or another external client, requests\n    sent through that authenticated connection are treated as instructions from you or an authorized user of your\n    account.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://postonce.to/llms.txt\n  x-probed: https://postonce.to\n"
source_yaml_url: https://artifacts.apis.io/postonce/ai-preferences/postonce-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from PostOnce's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Social Media
- Automation
- Marketing
---
