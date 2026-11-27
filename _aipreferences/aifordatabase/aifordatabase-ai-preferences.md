---
api_specs:
- filename: aifordatabase-chat-api-openapi.yml
  format: yaml
  label: AI for Database Chat API
  slug: aifordatabase-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifordatabase/openapi/aifordatabase-chat-api-openapi.yml
- filename: aifordatabase-connections-api-openapi.yml
  format: yaml
  label: AI for Database Connections API
  slug: aifordatabase-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifordatabase/openapi/aifordatabase-connections-api-openapi.yml
- filename: aifordatabase-conversations-api-openapi.yml
  format: yaml
  label: AI for Database Conversations API
  slug: aifordatabase-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifordatabase/openapi/aifordatabase-conversations-api-openapi.yml
- filename: aifordatabase-dashboards-api-openapi.yml
  format: yaml
  label: AI for Database Dashboards API
  slug: aifordatabase-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifordatabase/openapi/aifordatabase-dashboards-api-openapi.yml
- filename: aifordatabase-keys-api-openapi.yml
  format: yaml
  label: AI for Database Keys API
  slug: aifordatabase-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifordatabase/openapi/aifordatabase-keys-api-openapi.yml
- filename: aifordatabase-metrics-api-openapi.yml
  format: yaml
  label: AI for Database Metrics API
  slug: aifordatabase-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifordatabase/openapi/aifordatabase-metrics-api-openapi.yml
- filename: aifordatabase-query-approval-api-openapi.yml
  format: yaml
  label: AI for Database Query Approval API
  slug: aifordatabase-query-approval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifordatabase/openapi/aifordatabase-query-approval-api-openapi.yml
- filename: aifordatabase-saved-queries-api-openapi.yml
  format: yaml
  label: AI for Database Saved Queries API
  slug: aifordatabase-saved-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifordatabase/openapi/aifordatabase-saved-queries-api-openapi.yml
- filename: aifordatabase-usage-api-openapi.yml
  format: yaml
  label: AI for Database Usage API
  slug: aifordatabase-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifordatabase/openapi/aifordatabase-usage-api-openapi.yml
- filename: aifordatabase-webhooks-api-openapi.yml
  format: yaml
  label: AI for Database Webhooks API
  slug: aifordatabase-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifordatabase/openapi/aifordatabase-webhooks-api-openapi.yml
- filename: aifordatabase-workflow-credentials-api-openapi.yml
  format: yaml
  label: AI for Database Workflow Credentials API
  slug: aifordatabase-workflow-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifordatabase/openapi/aifordatabase-workflow-credentials-api-openapi.yml
- filename: aifordatabase-workflows-api-openapi.yml
  format: yaml
  label: AI for Database Workflows API
  slug: aifordatabase-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aifordatabase/openapi/aifordatabase-workflows-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: we route your prompts and relevant database metadata (such as schema information and query results) through third-party AI model providers
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.aifordatabase.com/llms.txt
    x-probed: https://www.aifordatabase.com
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
name: AI for Database
provenance_date: '2026-11-09'
provider_name: AI for Database
provider_slug: aifordatabase
slug: aifordatabase-ai-preferences
source_date: '2026-11-09'
source_filename: aifordatabase-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.aifordatabase.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AI for Database\naid: aifordatabase\nurl: https://www.aifordatabase.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: we route your prompts and relevant database metadata (such as schema information and query results) through\n    third-party AI model providers\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://www.aifordatabase.com/llms.txt\n  x-probed: https://www.aifordatabase.com\n"
source_yaml_url: https://artifacts.apis.io/aifordatabase/ai-preferences/aifordatabase-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from AI for Database's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Database
- Analytics
- Developer Tools
- Natural Language Query
- Text-to-SQL
- Dashboards
- Business Intelligence
- Workflow Automation
- Alerts
- Agent-Native
- Llms.txt
- OpenAPI
- Webhook
- MCP
- PostgreSQL
- MySQL
- MongoDB
---
