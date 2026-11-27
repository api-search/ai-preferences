---
api_specs:
- filename: eventwren-accounts-api-openapi.yml
  format: yaml
  label: Eventwren Accounts API
  slug: eventwren-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventwren/openapi/eventwren-accounts-api-openapi.yml
- filename: eventwren-discovery-api-openapi.yml
  format: yaml
  label: Eventwren Discovery API
  slug: eventwren-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventwren/openapi/eventwren-discovery-api-openapi.yml
- filename: eventwren-posts-api-openapi.yml
  format: yaml
  label: Eventwren Posts API
  slug: eventwren-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventwren/openapi/eventwren-posts-api-openapi.yml
- filename: eventwren-webhooks-api-openapi.yml
  format: yaml
  label: Eventwren Webhooks API
  slug: eventwren-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventwren/openapi/eventwren-webhooks-api-openapi.yml
- filename: eventwren-oauth-api-openapi.yml
  format: yaml
  label: Eventwren OAuth API
  slug: eventwren-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eventwren/openapi/eventwren-oauth-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are responsible for everything posted with your account and its API keys, including by agents you allow to use them.
  agent_onboarding:
    stance: conditional
    text: An account belongs to a person or organisation (“you”), even when an AI agent creates it and uses it.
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
    llms_txt_url: https://eventwren.com/llms.txt
    x-probed: https://eventwren.com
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
name: Eventwren
provenance_date: '2026-11-09'
provider_name: Eventwren
provider_slug: eventwren
slug: eventwren-ai-preferences
source_date: '2026-11-09'
source_filename: eventwren-ai-preferences.yml
source_heading: AI Preferences
source_page: https://eventwren.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Eventwren\naid: eventwren\nurl: https://eventwren.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://eventwren.com/policy/\n  - https://eventwren.com/terms/\ntrain_ai:\n  stance: conditional\n  text: which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose, with credit\n    to your handle.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: An account belongs to a person or organisation (“you”), even when an AI agent creates it and uses it.\nagent_actions:\n  stance: conditional\n\
  \  text: You are responsible for everything posted with your account and its API keys, including by agents you allow\n    to use them.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://eventwren.com/llms.txt\n  x-probed: https://eventwren.com\n"
source_yaml_url: https://artifacts.apis.io/eventwren/ai-preferences/eventwren-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Eventwren's own page on 2026-11-09.
synthetic: false
tags:
- Agents
- MCP
- Event
- Calendar
- Content Moderation
- Publishing
---
