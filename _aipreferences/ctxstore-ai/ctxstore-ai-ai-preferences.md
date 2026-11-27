---
api_specs:
- filename: ctxstore-ai-account-api-openapi.yml
  format: yaml
  label: ctxstore.ai Account API
  slug: ctxstore-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-account-api-openapi.yml
- filename: ctxstore-ai-admin-api-openapi.yml
  format: yaml
  label: ctxstore.ai Admin API
  slug: ctxstore-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-admin-api-openapi.yml
- filename: ctxstore-ai-context-api-openapi.yml
  format: yaml
  label: ctxstore.ai Context API
  slug: ctxstore-ai-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-context-api-openapi.yml
- filename: ctxstore-ai-events-api-openapi.yml
  format: yaml
  label: ctxstore.ai Events API
  slug: ctxstore-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-events-api-openapi.yml
- filename: ctxstore-ai-facts-api-openapi.yml
  format: yaml
  label: ctxstore.ai Facts API
  slug: ctxstore-ai-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-facts-api-openapi.yml
- filename: ctxstore-ai-openapi-json-api-openapi.yml
  format: yaml
  label: ctxstore.ai Openapi.json API
  slug: ctxstore-ai-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-openapi-json-api-openapi.yml
- filename: ctxstore-ai-search-api-openapi.yml
  format: yaml
  label: ctxstore.ai Search API
  slug: ctxstore-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-search-api-openapi.yml
- filename: ctxstore-ai-stats-api-openapi.yml
  format: yaml
  label: ctxstore.ai Stats API
  slug: ctxstore-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-stats-api-openapi.yml
- filename: ctxstore-ai-users-api-openapi.yml
  format: yaml
  label: ctxstore.ai Users API
  slug: ctxstore-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ctxstore-ai/openapi/ctxstore-ai-users-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Use automated scripts to bulk-provision free accounts (session farming)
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
    llms_txt_url: https://ctxstore.ai/llms.txt
    x-probed: https://ctxstore.ai
  train_ai:
    stance: prohibited
    text: We do not use your stored content to train AI models or for any purpose other than operating the Service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: ctxstore.ai
provenance_date: '2026-11-09'
provider_name: ctxstore.ai
provider_slug: ctxstore-ai
slug: ctxstore-ai-ai-preferences
source_date: '2026-11-09'
source_filename: ctxstore-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ctxstore.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: ctxstore.ai\naid: ctxstore-ai\nurl: https://ctxstore.ai/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your stored content to train AI models or for any purpose other than operating the Service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Use automated scripts to bulk-provision free accounts (session farming)\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ true\n  ai_txt_url: null\n  llms_txt_url: https://ctxstore.ai/llms.txt\n  x-probed: https://ctxstore.ai\n"
source_yaml_url: https://artifacts.apis.io/ctxstore-ai/ai-preferences/ctxstore-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
summary_line: 2 quoted statements, read from ctxstore.ai's own page on 2026-11-09.
synthetic: false
tags:
- Company
- AI Agents
- Memory
- MCP
- Context Management
- Developer Tools
---
