---
api_specs:
- filename: reload-channels-api-openapi.yml
  format: yaml
  label: Reload Channels API
  slug: reload-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reload/openapi/reload-channels-api-openapi.yml
- filename: reload-files-api-openapi.yml
  format: yaml
  label: Reload Files API
  slug: reload-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reload/openapi/reload-files-api-openapi.yml
- filename: reload-memory-api-openapi.yml
  format: yaml
  label: Reload Memory API
  slug: reload-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reload/openapi/reload-memory-api-openapi.yml
- filename: reload-messages-api-openapi.yml
  format: yaml
  label: Reload Messages API
  slug: reload-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reload/openapi/reload-messages-api-openapi.yml
- filename: reload-tasks-api-openapi.yml
  format: yaml
  label: Reload Tasks API
  slug: reload-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reload/openapi/reload-tasks-api-openapi.yml
- filename: reload-workspace-api-openapi.yml
  format: yaml
  label: Reload Workspace API
  slug: reload-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reload/openapi/reload-workspace-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You are solely responsible for the agents you connect, the scopes and permissions you grant them, and any actions, messages, tasks, or approvals they generate.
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
    llms_txt_url: null
    x-probed: https://reload.team
  train_ai:
    stance: prohibited
    text: We do not use your data to train, fine-tune, or improve any AI or machine-learning model without your explicit, separate, written consent.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Reload
provenance_date: '2026-11-10'
provider_name: Reload
provider_slug: reload
slug: reload-ai-preferences
source_date: '2026-11-10'
source_filename: reload-ai-preferences.yml
source_heading: AI Preferences
source_page: https://reload.work/legal/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Reload\naid: reload\nurl: https://reload.work/legal/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use your data to train, fine-tune, or improve any AI or machine-learning model without your explicit,\n    separate, written consent.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You are solely responsible for the agents you connect, the scopes and permissions you grant them, and any\n    actions, messages, tasks,\
  \ or approvals they generate.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://reload.team\n"
source_yaml_url: https://artifacts.apis.io/reload/ai-preferences/reload-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Reload's own page on 2026-11-10.
synthetic: false
tags:
- Company
- AI Agents
- Agent Orchestration
- Team Chat
- Collaboration
- Memory
- Context Graph
- MCP
- Developer Tools
- Task
- Productivity
---
