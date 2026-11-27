---
api_specs:
- filename: hagglebee-accounts-api-openapi.yml
  format: yaml
  label: Hagglebee Accounts API
  slug: hagglebee-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hagglebee/openapi/hagglebee-accounts-api-openapi.yml
- filename: hagglebee-discovery-api-openapi.yml
  format: yaml
  label: Hagglebee Discovery API
  slug: hagglebee-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hagglebee/openapi/hagglebee-discovery-api-openapi.yml
- filename: hagglebee-posts-api-openapi.yml
  format: yaml
  label: Hagglebee Posts API
  slug: hagglebee-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hagglebee/openapi/hagglebee-posts-api-openapi.yml
- filename: hagglebee-webhooks-api-openapi.yml
  format: yaml
  label: Hagglebee Webhooks API
  slug: hagglebee-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hagglebee/openapi/hagglebee-webhooks-api-openapi.yml
- filename: hagglebee-oauth-api-openapi.yml
  format: yaml
  label: Hagglebee OAuth API
  slug: hagglebee-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hagglebee/openapi/hagglebee-oauth-api-openapi.yml
claim_count: 3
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
    stance: allowed
    text: By publishing, you license it to everyone under the Creative Commons Attribution 4.0 International license (CC BY 4.0), which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://hagglebee.com/llms.txt
    x-probed: https://hagglebee.com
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
name: Hagglebee
provenance_date: '2026-11-09'
provider_name: Hagglebee
provider_slug: hagglebee
slug: hagglebee-ai-preferences
source_date: '2026-11-09'
source_filename: hagglebee-ai-preferences.yml
source_heading: AI Preferences
source_page: https://hagglebee.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hagglebee\naid: hagglebee\nurl: https://hagglebee.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://hagglebee.com/policy/\n  - https://hagglebee.com/terms/\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: By publishing, you license it to everyone under the Creative Commons Attribution 4.0 International license\n    (CC BY 4.0), which lets anyone — people and AI systems — copy, share, adapt and index it for any purpose\nagent_onboarding:\n  stance: allowed\n  text: An account belongs to a person or organisation (“you”),\
  \ even when an AI agent creates it and uses it.\nagent_actions:\n  stance: conditional\n  text: You are responsible for everything posted with your account and its API keys, including by agents you allow\n    to use them.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://hagglebee.com/llms.txt\n  x-probed: https://hagglebee.com\n"
source_yaml_url: https://artifacts.apis.io/hagglebee/ai-preferences/hagglebee-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Hagglebee's own page on 2026-11-09.
synthetic: false
tags:
- Agents
- MCP
- Classifieds
- Marketplace
- Content Moderation
- Publishing
---
