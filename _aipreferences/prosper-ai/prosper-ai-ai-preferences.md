---
api_specs:
- filename: prosper-ai-api-keys-api-openapi.yml
  format: yaml
  label: Prosper AI API Keys API
  slug: prosper-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosper-ai/openapi/prosper-ai-api-keys-api-openapi.yml
- filename: prosper-ai-call-logs-api-openapi.yml
  format: yaml
  label: Prosper AI Call Logs API
  slug: prosper-ai-call-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosper-ai/openapi/prosper-ai-call-logs-api-openapi.yml
- filename: prosper-ai-campaigns-api-openapi.yml
  format: yaml
  label: Prosper AI Campaigns API
  slug: prosper-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosper-ai/openapi/prosper-ai-campaigns-api-openapi.yml
- filename: prosper-ai-live-calls-api-openapi.yml
  format: yaml
  label: Prosper AI Live Calls API
  slug: prosper-ai-live-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosper-ai/openapi/prosper-ai-live-calls-api-openapi.yml
- filename: prosper-ai-status-api-openapi.yml
  format: yaml
  label: Prosper AI Status API
  slug: prosper-ai-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosper-ai/openapi/prosper-ai-status-api-openapi.yml
- filename: prosper-ai-targets-api-openapi.yml
  format: yaml
  label: Prosper AI Targets API
  slug: prosper-ai-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosper-ai/openapi/prosper-ai-targets-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to generate automated searches, requests, or queries to (or to strip, scrape, or mine data from) the Site
  agent_onboarding:
    stance: prohibited
    text: use software or automated agents or scripts to produce multiple accounts on the Site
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
    llms_txt_url: https://www.getprosper.ai/llms.txt
    x-probed: https://www.getprosper.ai
  train_ai:
    stance: prohibited
    text: Neither Prosper Tech, Inc. nor any third-party contracted by us will use the data provided by users to train or enhance artificial intelligence or other models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Prosper AI
provenance_date: '2026-11-10'
provider_name: Prosper AI
provider_slug: prosper-ai
slug: prosper-ai-ai-preferences
source_date: '2026-11-10'
source_filename: prosper-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getprosper.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Prosper AI\naid: prosper-ai\nurl: https://www.getprosper.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Neither Prosper Tech, Inc. nor any third-party contracted by us will use the data provided by users to train\n    or enhance artificial intelligence or other models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: use software or automated agents or scripts to produce multiple accounts on the Site\nagent_actions:\n  stance: prohibited\n  text: to generate automated searches,\
  \ requests, or queries to (or to strip, scrape, or mine data from) the Site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.getprosper.ai/llms.txt\n  x-probed: https://www.getprosper.ai\n"
source_yaml_url: https://artifacts.apis.io/prosper-ai/ai-preferences/prosper-ai-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Prosper AI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Healthcare
- Voice AI
- Revenue Cycle Management
- Patient Access
- EHR Integration
- AI Agents
- MCP
---
