---
api_specs:
- filename: langdock-agent-api-openapi.yml
  format: yaml
  label: Langdock Agent API
  slug: langdock-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-agent-api-openapi.yml
- filename: langdock-agent-build-api-openapi.yml
  format: yaml
  label: Langdock Agent Build API
  slug: langdock-agent-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-agent-build-api-openapi.yml
- filename: langdock-attachments-api-openapi.yml
  format: yaml
  label: Langdock Attachments API
  slug: langdock-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-attachments-api-openapi.yml
- filename: langdock-audit-logs-api-openapi.yml
  format: yaml
  label: Langdock Audit Logs API
  slug: langdock-audit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-audit-logs-api-openapi.yml
- filename: langdock-embeddings-api-openapi.yml
  format: yaml
  label: Langdock Embeddings API
  slug: langdock-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-embeddings-api-openapi.yml
- filename: langdock-fim-api-openapi.yml
  format: yaml
  label: Langdock Fim API
  slug: langdock-fim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-fim-api-openapi.yml
- filename: langdock-google-api-openapi.yml
  format: yaml
  label: Langdock Google API
  slug: langdock-google-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-google-api-openapi.yml
- filename: langdock-knowledge-api-openapi.yml
  format: yaml
  label: Langdock Knowledge API
  slug: langdock-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-knowledge-api-openapi.yml
- filename: langdock-messages-api-openapi.yml
  format: yaml
  label: Langdock Messages API
  slug: langdock-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-messages-api-openapi.yml
- filename: langdock-skills-api-openapi.yml
  format: yaml
  label: Langdock Skills API
  slug: langdock-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-skills-api-openapi.yml
- filename: langdock-usage-export-api-openapi.yml
  format: yaml
  label: Langdock Usage Export API
  slug: langdock-usage-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-usage-export-api-openapi.yml
- filename: langdock-user-management-api-openapi.yml
  format: yaml
  label: Langdock User Management API
  slug: langdock-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-user-management-api-openapi.yml
- filename: langdock-images-api-openapi.yml
  format: yaml
  label: Langdock Images API
  slug: langdock-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-images-api-openapi.yml
- filename: langdock-prompts-api-openapi.yml
  format: yaml
  label: Langdock Prompts API
  slug: langdock-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-prompts-api-openapi.yml
- filename: langdock-responses-api-openapi.yml
  format: yaml
  label: Langdock Responses API
  slug: langdock-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-responses-api-openapi.yml
- filename: langdock-scheduled-tasks-api-openapi.yml
  format: yaml
  label: Langdock Scheduled Tasks API
  slug: langdock-scheduled-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-scheduled-tasks-api-openapi.yml
- filename: langdock-workflow-run-export-api-openapi.yml
  format: yaml
  label: Langdock Workflow Run Export API
  slug: langdock-workflow-run-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-workflow-run-export-api-openapi.yml
- filename: langdock-workflows-api-openapi.yml
  format: yaml
  label: Langdock Workflows API
  slug: langdock-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-workflows-api-openapi.yml
- filename: langdock-chat-completions-api-openapi.yml
  format: yaml
  label: Langdock Chat Completions API
  slug: langdock-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/langdock/openapi/langdock-chat-completions-api-openapi.yml
claim_count: 5
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: in an abusive manner, in particular to interfere with the integrity or availability of the Platform
  agent_onboarding:
    stance: prohibited
    text: circumvent security mechanisms (e.g., by using bots, scripts or automated means to create accounts)
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Platform transmits Users’ requests or inputs
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.langdock.com
  train_ai:
    stance: prohibited
    text: Langdock does not use Customer Content to develop, train or improve AI Models.
  train_genai:
    stance: prohibited
    text: Langdock does not use Customer Content to develop, train or improve AI Models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Langdock
provenance_date: '2026-11-09'
provider_name: Langdock
provider_slug: langdock
slug: langdock-ai-preferences
source_date: '2026-11-09'
source_filename: langdock-ai-preferences.yml
source_heading: AI Preferences
source_page: https://langdock.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Langdock\naid: langdock\nurl: https://langdock.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Langdock does not use Customer Content to develop, train or improve AI Models.\ntrain_genai:\n  stance: prohibited\n  text: Langdock does not use Customer Content to develop, train or improve AI Models.\nai_use:\n  stance: allowed\n  text: The Platform transmits Users’ requests or inputs\nagent_onboarding:\n  stance: prohibited\n  text: circumvent security mechanisms (e.g., by using bots, scripts or automated means to create accounts)\nagent_actions:\n  stance: prohibited\n  text: in\
  \ an abusive manner, in particular to interfere with the integrity or availability of the Platform\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.langdock.com\n"
source_yaml_url: https://artifacts.apis.io/langdock/ai-preferences/langdock-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_onboarding
- agent_actions
summary_line: 5 quoted statements, read from Langdock's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Enterprise AI
- LLM
- Agents
- MCP
- Workflows
- Knowledge Management
- Germany
- Europe
---
