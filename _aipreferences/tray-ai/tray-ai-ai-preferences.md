---
api_specs:
- filename: tray-ai-authentication-api-openapi.yml
  format: yaml
  label: Tray.ai Authentication API
  slug: tray-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tray-ai/openapi/tray-ai-authentication-api-openapi.yml
- filename: tray-ai-authentications-api-openapi.yml
  format: yaml
  label: Tray.ai Authentications API
  slug: tray-ai-authentications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tray-ai/openapi/tray-ai-authentications-api-openapi.yml
- filename: tray-ai-call-connector-api-openapi.yml
  format: yaml
  label: Tray.ai Call Connector API
  slug: tray-ai-call-connector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tray-ai/openapi/tray-ai-call-connector-api-openapi.yml
- filename: tray-ai-connectors-api-openapi.yml
  format: yaml
  label: Tray.ai Connectors API
  slug: tray-ai-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tray-ai/openapi/tray-ai-connectors-api-openapi.yml
- filename: tray-ai-deployments-api-openapi.yml
  format: yaml
  label: Tray.ai Deployments API
  slug: tray-ai-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tray-ai/openapi/tray-ai-deployments-api-openapi.yml
- filename: tray-ai-projects-api-openapi.yml
  format: yaml
  label: Tray.ai Projects API
  slug: tray-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tray-ai/openapi/tray-ai-projects-api-openapi.yml
- filename: tray-ai-solution-instances-api-openapi.yml
  format: yaml
  label: Tray.ai Solution Instances API
  slug: tray-ai-solution-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tray-ai/openapi/tray-ai-solution-instances-api-openapi.yml
- filename: tray-ai-solutions-api-openapi.yml
  format: yaml
  label: Tray.ai Solutions API
  slug: tray-ai-solutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tray-ai/openapi/tray-ai-solutions-api-openapi.yml
- filename: tray-ai-triggers-api-openapi.yml
  format: yaml
  label: Tray.ai Triggers API
  slug: tray-ai-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tray-ai/openapi/tray-ai-triggers-api-openapi.yml
- filename: tray-ai-users-api-openapi.yml
  format: yaml
  label: Tray.ai Users API
  slug: tray-ai-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tray-ai/openapi/tray-ai-users-api-openapi.yml
- filename: tray-ai-workflows-api-openapi.yml
  format: yaml
  label: Tray.ai Workflows API
  slug: tray-ai-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tray-ai/openapi/tray-ai-workflows-api-openapi.yml
- filename: tray-ai-workspaces-api-openapi.yml
  format: yaml
  label: Tray.ai Workspaces API
  slug: tray-ai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tray-ai/openapi/tray-ai-workspaces-api-openapi.yml
- filename: tray-ai-agent-groups-api-openapi.yml
  format: yaml
  label: Tray.ai Agent Groups API
  slug: tray-ai-agent-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tray-ai/openapi/tray-ai-agent-groups-api-openapi.yml
- filename: tray-ai-agent-instances-api-openapi.yml
  format: yaml
  label: Tray.ai Agent Instances API
  slug: tray-ai-agent-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tray-ai/openapi/tray-ai-agent-instances-api-openapi.yml
- filename: tray-ai-permissions-api-openapi.yml
  format: yaml
  label: Tray.ai Permissions API
  slug: tray-ai-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tray-ai/openapi/tray-ai-permissions-api-openapi.yml
claim_count: 3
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
    stance: conditional
    text: Customer’s administrative user may disable Merlin AI in Customer’s account settings.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://tray.ai/llms.txt
    x-probed: https://tray.ai
  train_ai:
    stance: prohibited
    text: Tray will not use Customer Data to (i) train any large language models or artificial intelligence systems, or (ii) to generate any output for other customers.
  train_genai:
    stance: prohibited
    text: Tray will not use Customer Data to (i) train any large language models or artificial intelligence systems
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Tray.ai
provenance_date: '2026-11-10'
provider_name: Tray.ai
provider_slug: tray-ai
slug: tray-ai-ai-preferences
source_date: '2026-11-10'
source_filename: tray-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tray.ai/legal/msa/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tray.ai\naid: tray-ai\nurl: https://tray.ai/legal/msa/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Tray will not use Customer Data to (i) train any large language models or artificial intelligence systems,\n    or (ii) to generate any output for other customers.\ntrain_genai:\n  stance: prohibited\n  text: Tray will not use Customer Data to (i) train any large language models or artificial intelligence systems\nai_use:\n  stance: conditional\n  text: Customer’s administrative user may disable Merlin AI in Customer’s account settings.\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://tray.ai/llms.txt\n  x-probed: https://tray.ai\n"
source_yaml_url: https://artifacts.apis.io/tray-ai/ai-preferences/tray-ai-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
summary_line: 3 quoted statements, read from Tray.ai's own page on 2026-11-10.
synthetic: false
tags:
- Automation
- Integration
- iPaaS
- AI Agents
- MCP
- Orchestration
- Workflow Automation
- Connectors
- Agent Gateway
- Embedded Integration
- Enterprise Automation
---
