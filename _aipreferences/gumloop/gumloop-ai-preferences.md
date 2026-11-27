---
api_specs:
- filename: gumloop-agents-api-openapi.yml
  format: yaml
  label: Gumloop Agents API
  slug: gumloop-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumloop/openapi/gumloop-agents-api-openapi.yml
- filename: gumloop-artifacts-api-openapi.yml
  format: yaml
  label: Gumloop Artifacts API
  slug: gumloop-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumloop/openapi/gumloop-artifacts-api-openapi.yml
- filename: gumloop-brain-api-openapi.yml
  format: yaml
  label: Gumloop Brain API
  slug: gumloop-brain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumloop/openapi/gumloop-brain-api-openapi.yml
- filename: gumloop-chat-completions-api-openapi.yml
  format: yaml
  label: Gumloop Chat completions API
  slug: gumloop-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumloop/openapi/gumloop-chat-completions-api-openapi.yml
- filename: gumloop-data-access-api-openapi.yml
  format: yaml
  label: Gumloop Data Access API
  slug: gumloop-data-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumloop/openapi/gumloop-data-access-api-openapi.yml
- filename: gumloop-evaluations-api-openapi.yml
  format: yaml
  label: Gumloop Evaluations API
  slug: gumloop-evaluations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumloop/openapi/gumloop-evaluations-api-openapi.yml
- filename: gumloop-execution-api-openapi.yml
  format: yaml
  label: Gumloop Execution API
  slug: gumloop-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumloop/openapi/gumloop-execution-api-openapi.yml
- filename: gumloop-file-handling-api-openapi.yml
  format: yaml
  label: Gumloop File Handling API
  slug: gumloop-file-handling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumloop/openapi/gumloop-file-handling-api-openapi.yml
- filename: gumloop-mcp-api-openapi.yml
  format: yaml
  label: Gumloop MCP API
  slug: gumloop-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumloop/openapi/gumloop-mcp-api-openapi.yml
- filename: gumloop-models-api-openapi.yml
  format: yaml
  label: Gumloop Models API
  slug: gumloop-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumloop/openapi/gumloop-models-api-openapi.yml
- filename: gumloop-organization-api-openapi.yml
  format: yaml
  label: Gumloop Organization API
  slug: gumloop-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumloop/openapi/gumloop-organization-api-openapi.yml
- filename: gumloop-sessions-api-openapi.yml
  format: yaml
  label: Gumloop Sessions API
  slug: gumloop-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumloop/openapi/gumloop-sessions-api-openapi.yml
- filename: gumloop-skills-api-openapi.yml
  format: yaml
  label: Gumloop Skills API
  slug: gumloop-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumloop/openapi/gumloop-skills-api-openapi.yml
- filename: gumloop-teams-api-openapi.yml
  format: yaml
  label: Gumloop Teams API
  slug: gumloop-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gumloop/openapi/gumloop-teams-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access Service for any purpose, including monitoring or copying any of the material on Service.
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
    llms_txt_url: https://www.gumloop.com/llms.txt
    x-probed: https://www.gumloop.com
  train_ai:
    stance: conditional
    text: unless you use the Service on the Enterprise Tier under a signed agreement with us, to develop, train, and improve our AI models as described in our Privacy Policy.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Gumloop
provenance_date: '2026-11-09'
provider_name: Gumloop
provider_slug: gumloop
slug: gumloop-ai-preferences
source_date: '2026-11-09'
source_filename: gumloop-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.gumloop.com/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Gumloop\naid: gumloop\nurl: https://www.gumloop.com/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: unless you use the Service on the Enterprise Tier under a signed agreement with us, to develop, train, and\n    improve our AI models as described in our Privacy Policy.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic device, process, or means to access Service for any purpose, including\n    monitoring\
  \ or copying any of the material on Service.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.gumloop.com/llms.txt\n  x-probed: https://www.gumloop.com\n"
source_yaml_url: https://artifacts.apis.io/gumloop/ai-preferences/gumloop-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Gumloop's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- AI Agents
- Automation
- Workflow Automation
- Agent Platform
- MCP
- LLM
- No-Code
- Developer Tools
---
