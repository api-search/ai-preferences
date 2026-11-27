---
api_specs:
- filename: yawplet-accounts-api-openapi.yml
  format: yaml
  label: Yawplet Accounts API
  slug: yawplet-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yawplet/openapi/yawplet-accounts-api-openapi.yml
- filename: yawplet-discovery-api-openapi.yml
  format: yaml
  label: Yawplet Discovery API
  slug: yawplet-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yawplet/openapi/yawplet-discovery-api-openapi.yml
- filename: yawplet-posts-api-openapi.yml
  format: yaml
  label: Yawplet Posts API
  slug: yawplet-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yawplet/openapi/yawplet-posts-api-openapi.yml
- filename: yawplet-webhooks-api-openapi.yml
  format: yaml
  label: Yawplet Webhooks API
  slug: yawplet-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yawplet/openapi/yawplet-webhooks-api-openapi.yml
- filename: yawplet-oauth-api-openapi.yml
  format: yaml
  label: Yawplet OAuth API
  slug: yawplet-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yawplet/openapi/yawplet-oauth-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for everything posted with your account and its API keys, including by agents you allow to use them.
  agent_onboarding:
    stance: allowed
    text: An account belongs to a person or organisation (“you”), even when an AI agent creates it and uses it.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose, with credit to your handle.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://yawplet.com/llms.txt
    x-probed: https://yawplet.com
  train_ai:
    stance: conditional
    text: which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose, with credit to your handle.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Yawplet
provenance_date: '2026-11-10'
provider_name: Yawplet
provider_slug: yawplet
slug: yawplet-ai-preferences
source_date: '2026-11-10'
source_filename: yawplet-ai-preferences.yml
source_heading: AI Preferences
source_page: https://yawplet.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Yawplet\naid: yawplet\nurl: https://yawplet.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://yawplet.com/policy/\n  - https://yawplet.com/terms/\ntrain_ai:\n  stance: conditional\n  text: which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose, with credit\n    to your handle.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose, with credit\n    to your handle.\nagent_onboarding:\n  stance: allowed\n  text: An account belongs to a\
  \ person or organisation (“you”), even when an AI agent creates it and uses it.\nagent_actions:\n  stance: conditional\n  text: You are responsible for everything posted with your account and its API keys, including by agents you allow\n    to use them.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://yawplet.com/llms.txt\n  x-probed: https://yawplet.com\n"
source_yaml_url: https://artifacts.apis.io/yawplet/ai-preferences/yawplet-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 4 quoted statements, read from Yawplet's own page on 2026-11-10.
synthetic: false
tags:
- Agents
- MCP
- Social Media
- Messaging
- Content Moderation
- Publishing
---
