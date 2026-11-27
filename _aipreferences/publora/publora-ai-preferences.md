---
api_specs:
- filename: publora-connections-api-openapi.yml
  format: yaml
  label: Publora Connections API
  slug: publora-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-connections-api-openapi.yml
- filename: publora-linkedin-analytics-api-openapi.yml
  format: yaml
  label: Publora LinkedIn Analytics API
  slug: publora-linkedin-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-linkedin-analytics-api-openapi.yml
- filename: publora-logs-api-openapi.yml
  format: yaml
  label: Publora Logs API
  slug: publora-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-logs-api-openapi.yml
- filename: publora-media-api-openapi.yml
  format: yaml
  label: Publora Media API
  slug: publora-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-media-api-openapi.yml
- filename: publora-platform-analytics-api-openapi.yml
  format: yaml
  label: Publora Platform Analytics API
  slug: publora-platform-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-platform-analytics-api-openapi.yml
- filename: publora-posts-api-openapi.yml
  format: yaml
  label: Publora Posts API
  slug: publora-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-posts-api-openapi.yml
- filename: publora-webhooks-api-openapi.yml
  format: yaml
  label: Publora Webhooks API
  slug: publora-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-webhooks-api-openapi.yml
- filename: publora-workspace-api-openapi.yml
  format: yaml
  label: Publora Workspace API
  slug: publora-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/publora/openapi/publora-workspace-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Scrape or harvest data without permission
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
    llms_txt_url: https://publora.com/llms.txt
    x-probed: https://publora.com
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
name: Publora
provenance_date: '2026-11-10'
provider_name: Publora
provider_slug: publora
slug: publora-ai-preferences
source_date: '2026-11-10'
source_filename: publora-ai-preferences.yml
source_heading: AI Preferences
source_page: https://publora.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Publora\naid: publora\nurl: https://publora.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Scrape or harvest data without permission\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://publora.com/llms.txt\n  x-probed: https://publora.com\n"
source_yaml_url: https://artifacts.apis.io/publora/ai-preferences/publora-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Publora's own page on 2026-11-10.
synthetic: false
tags:
- Social Media
- Publishing
- Scheduling
- MCP
- Content
- Social Media Management
- Webhook
- AI Agents
---
