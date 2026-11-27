---
api_specs:
- filename: craaft-io-attachments-api-openapi.yml
  format: yaml
  label: craaft Attachments API
  slug: craaft-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-attachments-api-openapi.yml
- filename: craaft-io-board-templates-api-openapi.yml
  format: yaml
  label: craaft Board Templates API
  slug: craaft-io-board-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-board-templates-api-openapi.yml
- filename: craaft-io-cards-api-openapi.yml
  format: yaml
  label: craaft Cards API
  slug: craaft-io-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-cards-api-openapi.yml
- filename: craaft-io-checklist-api-openapi.yml
  format: yaml
  label: craaft Checklist API
  slug: craaft-io-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-checklist-api-openapi.yml
- filename: craaft-io-columns-api-openapi.yml
  format: yaml
  label: craaft Columns API
  slug: craaft-io-columns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-columns-api-openapi.yml
- filename: craaft-io-comments-api-openapi.yml
  format: yaml
  label: craaft Comments API
  slug: craaft-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-comments-api-openapi.yml
- filename: craaft-io-imports-api-openapi.yml
  format: yaml
  label: craaft Imports API
  slug: craaft-io-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-imports-api-openapi.yml
- filename: craaft-io-invitations-api-openapi.yml
  format: yaml
  label: craaft Invitations API
  slug: craaft-io-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-invitations-api-openapi.yml
- filename: craaft-io-me-api-openapi.yml
  format: yaml
  label: craaft Me API
  slug: craaft-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-me-api-openapi.yml
- filename: craaft-io-members-api-openapi.yml
  format: yaml
  label: craaft Members API
  slug: craaft-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-members-api-openapi.yml
- filename: craaft-io-milestones-api-openapi.yml
  format: yaml
  label: craaft Milestones API
  slug: craaft-io-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-milestones-api-openapi.yml
- filename: craaft-io-projects-api-openapi.yml
  format: yaml
  label: craaft Projects API
  slug: craaft-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-projects-api-openapi.yml
- filename: craaft-io-public-api-openapi.yml
  format: yaml
  label: craaft Public API
  slug: craaft-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-public-api-openapi.yml
- filename: craaft-io-search-api-openapi.yml
  format: yaml
  label: craaft Search API
  slug: craaft-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-search-api-openapi.yml
- filename: craaft-io-users-api-openapi.yml
  format: yaml
  label: craaft Users API
  slug: craaft-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-users-api-openapi.yml
- filename: craaft-io-version-api-openapi.yml
  format: yaml
  label: craaft Version API
  slug: craaft-io-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-version-api-openapi.yml
- filename: craaft-io-webhooks-api-openapi.yml
  format: yaml
  label: craaft Webhooks API
  slug: craaft-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Reverse-engineer, scrape at scale, or use automated systems to access the Service in ways that aren't documented.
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
    llms_txt_url: https://craaft.io/llms.txt
    x-probed: https://craaft.io
  train_ai:
    stance: prohibited
    text: We don't use your content to train AI models, sell it, or share it with advertisers.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: craaft
provenance_date: '2026-11-09'
provider_name: craaft
provider_slug: craaft-io
slug: craaft-io-ai-preferences
source_date: '2026-11-09'
source_filename: craaft-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://craaft.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: craaft\naid: craaft-io\nurl: https://craaft.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We don't use your content to train AI models, sell it, or share it with advertisers.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Reverse-engineer, scrape at scale, or use automated systems to access the Service in ways that aren't documented.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://craaft.io/llms.txt\n  x-probed: https://craaft.io\n"
source_yaml_url: https://artifacts.apis.io/craaft-io/ai-preferences/craaft-io-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from craaft's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Task Management
- Kanban
- Project Management
- Productivity
- AI Agents
- MCP
- REST API
- Collaboration
---
