---
api_specs:
- filename: cnvs-app-ai-facing-api-openapi.yml
  format: yaml
  label: cnvs.app AI Facing API
  slug: cnvs-app-ai-facing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-ai-facing-api-openapi.yml
- filename: cnvs-app-boards-api-openapi.yml
  format: yaml
  label: cnvs.app Boards API
  slug: cnvs-app-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-boards-api-openapi.yml
- filename: cnvs-app-discovery-api-openapi.yml
  format: yaml
  label: cnvs.app Discovery API
  slug: cnvs-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-discovery-api-openapi.yml
- filename: cnvs-app-items-api-openapi.yml
  format: yaml
  label: cnvs.app Items API
  slug: cnvs-app-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-items-api-openapi.yml
- filename: cnvs-app-kanban-api-openapi.yml
  format: yaml
  label: cnvs.app Kanban API
  slug: cnvs-app-kanban-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-kanban-api-openapi.yml
- filename: cnvs-app-reads-api-openapi.yml
  format: yaml
  label: cnvs.app Reads API
  slug: cnvs-app-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-reads-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Actions performed through a connected AI agent are actions made on your behalf; review tool names, arguments, and destructive confirmations before approval.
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
    ai_txt_url: https://cnvs.app/ai.txt
    aipref_header: false
    content_signals: false
    llms_txt_url: https://cnvs.app/llms.txt
    x-probed: https://cnvs.app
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
name: cnvs.app
provenance_date: '2026-11-09'
provider_name: cnvs.app
provider_slug: cnvs-app
slug: cnvs-app-ai-preferences
source_date: '2026-11-09'
source_filename: cnvs-app-ai-preferences.yml
source_heading: AI Preferences
source_page: https://cnvs.app/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: cnvs.app\naid: cnvs-app\nurl: https://cnvs.app/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Actions performed through a connected AI agent are actions made on your behalf; review tool names, arguments,\n    and destructive confirmations before approval.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: https://cnvs.app/ai.txt\n\
  \  llms_txt_url: https://cnvs.app/llms.txt\n  x-probed: https://cnvs.app\n"
source_yaml_url: https://artifacts.apis.io/cnvs-app/ai-preferences/cnvs-app-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from cnvs.app's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Whiteboard
- Collaboration
- Real-Time
- Kanban
- MCP
- AI Agents
- Diagramming
---
