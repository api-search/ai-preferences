---
api_specs:
- filename: replicas-analytics-api-openapi.yml
  format: yaml
  label: Replicas Analytics API
  slug: replicas-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-analytics-api-openapi.yml
- filename: replicas-api-keys-api-openapi.yml
  format: yaml
  label: Replicas API Keys API
  slug: replicas-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-api-keys-api-openapi.yml
- filename: replicas-automation-api-openapi.yml
  format: yaml
  label: Replicas Automation API
  slug: replicas-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-automation-api-openapi.yml
- filename: replicas-credentials-api-openapi.yml
  format: yaml
  label: Replicas Credentials API
  slug: replicas-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-credentials-api-openapi.yml
- filename: replicas-downloads-api-openapi.yml
  format: yaml
  label: Replicas Downloads API
  slug: replicas-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-downloads-api-openapi.yml
- filename: replicas-environments-api-openapi.yml
  format: yaml
  label: Replicas Environments API
  slug: replicas-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-environments-api-openapi.yml
- filename: replicas-google-search-console-api-openapi.yml
  format: yaml
  label: Replicas Google Search Console API
  slug: replicas-google-search-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-google-search-console-api-openapi.yml
- filename: replicas-preview-api-openapi.yml
  format: yaml
  label: Replicas Preview API
  slug: replicas-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-preview-api-openapi.yml
- filename: replicas-profile-api-openapi.yml
  format: yaml
  label: Replicas Profile API
  slug: replicas-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-profile-api-openapi.yml
- filename: replicas-replica-api-openapi.yml
  format: yaml
  label: Replicas Replica API
  slug: replicas-replica-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-replica-api-openapi.yml
- filename: replicas-repository-api-openapi.yml
  format: yaml
  label: Replicas Repository API
  slug: replicas-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-repository-api-openapi.yml
- filename: replicas-slack-api-openapi.yml
  format: yaml
  label: Replicas Slack API
  slug: replicas-slack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-slack-api-openapi.yml
- filename: replicas-terminal-api-openapi.yml
  format: yaml
  label: Replicas Terminal API
  slug: replicas-terminal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replicas/openapi/replicas-terminal-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'Programmatic, scripted, or automated access to the Service is permitted only through one of the following sanctioned channels:'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: When you run an agent, the prompt, selected attachments, and relevant workspace context are processed by the AI agent or model provider you choose.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://replicas.dev/llms.txt
    x-probed: https://replicas.dev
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
name: Replicas
provenance_date: '2026-11-10'
provider_name: Replicas
provider_slug: replicas
slug: replicas-ai-preferences
source_date: '2026-11-10'
source_filename: replicas-ai-preferences.yml
source_heading: AI Preferences
source_page: https://replicas.dev/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Replicas\naid: replicas\nurl: https://replicas.dev/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: When you run an agent, the prompt, selected attachments, and relevant workspace context are processed by\n    the AI agent or model provider you choose.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'Programmatic, scripted, or automated access to the Service is permitted only through one of the following\n    sanctioned channels:'\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://replicas.dev/llms.txt\n  x-probed: https://replicas.dev\n"
source_yaml_url: https://artifacts.apis.io/replicas/ai-preferences/replicas-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Replicas's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Coding Agents
- Developer Tools
- Automation
- Cloud Workspaces
- MCP
- DevOps
---
