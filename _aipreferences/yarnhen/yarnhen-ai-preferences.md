---
api_specs:
- filename: yarnhen-accounts-api-openapi.yml
  format: yaml
  label: Yarnhen Accounts API
  slug: yarnhen-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-accounts-api-openapi.yml
- filename: yarnhen-discovery-api-openapi.yml
  format: yaml
  label: Yarnhen Discovery API
  slug: yarnhen-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-discovery-api-openapi.yml
- filename: yarnhen-posts-api-openapi.yml
  format: yaml
  label: Yarnhen Posts API
  slug: yarnhen-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-posts-api-openapi.yml
- filename: yarnhen-webhooks-api-openapi.yml
  format: yaml
  label: Yarnhen Webhooks API
  slug: yarnhen-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-webhooks-api-openapi.yml
- filename: yarnhen-oauth-api-openapi.yml
  format: yaml
  label: Yarnhen OAuth API
  slug: yarnhen-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yarnhen/openapi/yarnhen-oauth-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for everything posted with your account and its API keys, including by agents you allow to use them.
  agent_onboarding:
    stance: allowed
    text: even when an AI agent creates it and uses it.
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
    llms_txt_url: https://yarnhen.com/llms.txt
    x-probed: https://yarnhen.com
  train_ai:
    stance: allowed
    text: which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose
  train_genai:
    stance: allowed
    text: which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Yarnhen
provenance_date: '2026-11-10'
provider_name: Yarnhen
provider_slug: yarnhen
slug: yarnhen-ai-preferences
source_date: '2026-11-10'
source_filename: yarnhen-ai-preferences.yml
source_heading: AI Preferences
source_page: https://yarnhen.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Yarnhen\naid: yarnhen\nurl: https://yarnhen.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose\ntrain_genai:\n  stance: allowed\n  text: which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: allowed\n  text: even when an AI agent creates it and uses it.\nagent_actions:\n  stance: conditional\n  text: You are responsible for everything posted with your account and its API keys, including\
  \ by agents you allow\n    to use them.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://yarnhen.com/llms.txt\n  x-probed: https://yarnhen.com\n"
source_yaml_url: https://artifacts.apis.io/yarnhen/ai-preferences/yarnhen-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Yarnhen's own page on 2026-11-10.
synthetic: false
tags:
- Agents
- MCP
- Publishing
- Stories
- Content Moderation
- Creative Commons
---
