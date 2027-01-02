---
api_specs:
- filename: taskbullet-com-actions-api-openapi.yml
  format: yaml
  label: taskbullet-com Actions API
  slug: taskbullet-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-actions-api-openapi.yml
- filename: taskbullet-com-balance-api-openapi.yml
  format: yaml
  label: taskbullet-com Balance API
  slug: taskbullet-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-balance-api-openapi.yml
- filename: taskbullet-com-delegate-api-openapi.yml
  format: yaml
  label: taskbullet-com Delegate API
  slug: taskbullet-com-delegate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-delegate-api-openapi.yml
- filename: taskbullet-com-tasks-api-openapi.yml
  format: yaml
  label: taskbullet-com Tasks API
  slug: taskbullet-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskbullet-com/openapi/taskbullet-com-tasks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'If you connect Google Workspace: send emails via your Gmail account and create or read events on your Google Calendar, with your approval before any external action is taken.'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: TaskBullet AI is an AI assistant built into your client dashboard. It is an optional feature designed to help you delegate, plan, and manage work more efficiently.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://taskbullet.com/llms.txt
    x-probed: https://taskbullet.com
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
name: taskbullet-com
provenance_date: '2026-11-10'
provider_name: taskbullet-com
provider_slug: taskbullet-com
slug: taskbullet-com-ai-preferences
source_date: '2026-11-10'
source_filename: taskbullet-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://taskbullet.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: taskbullet-com\naid: taskbullet-com\nurl: https://taskbullet.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: TaskBullet AI is an AI assistant built into your client dashboard. It is an optional feature designed to\n    help you delegate, plan, and manage work more efficiently.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'If you connect Google Workspace: send emails via your Gmail account and create or read events on your Google\n\
  \    Calendar, with your approval before any external action is taken.'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://taskbullet.com/llms.txt\n  x-probed: https://taskbullet.com\n"
source_yaml_url: https://artifacts.apis.io/taskbullet-com/ai-preferences/taskbullet-com-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from taskbullet-com's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Virtual Assistant
- Software-as-a-Service
- US Business
- Productivity
---
