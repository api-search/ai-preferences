---
api_specs:
- filename: tale-dev-agents-api-openapi.yml
  format: yaml
  label: Tale Agents API
  slug: tale-dev-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-agents-api-openapi.yml
- filename: tale-dev-automations-api-openapi.yml
  format: yaml
  label: Tale Automations API
  slug: tale-dev-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-automations-api-openapi.yml
- filename: tale-dev-browser-sessions-api-openapi.yml
  format: yaml
  label: Tale Browser sessions API
  slug: tale-dev-browser-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-browser-sessions-api-openapi.yml
- filename: tale-dev-contacts-api-openapi.yml
  format: yaml
  label: Tale Contacts API
  slug: tale-dev-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-contacts-api-openapi.yml
- filename: tale-dev-conversations-api-openapi.yml
  format: yaml
  label: Tale Conversations API
  slug: tale-dev-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-conversations-api-openapi.yml
- filename: tale-dev-documents-api-openapi.yml
  format: yaml
  label: Tale Documents API
  slug: tale-dev-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-documents-api-openapi.yml
- filename: tale-dev-knowledge-api-openapi.yml
  format: yaml
  label: Tale Knowledge API
  slug: tale-dev-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-knowledge-api-openapi.yml
- filename: tale-dev-mcp-api-openapi.yml
  format: yaml
  label: Tale MCP API
  slug: tale-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-mcp-api-openapi.yml
- filename: tale-dev-model-endpoints-api-openapi.yml
  format: yaml
  label: Tale Model endpoints API
  slug: tale-dev-model-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-model-endpoints-api-openapi.yml
- filename: tale-dev-notifications-api-openapi.yml
  format: yaml
  label: Tale Notifications API
  slug: tale-dev-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-notifications-api-openapi.yml
- filename: tale-dev-organization-api-openapi.yml
  format: yaml
  label: Tale Organization API
  slug: tale-dev-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-organization-api-openapi.yml
- filename: tale-dev-products-api-openapi.yml
  format: yaml
  label: Tale Products API
  slug: tale-dev-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-products-api-openapi.yml
- filename: tale-dev-projects-api-openapi.yml
  format: yaml
  label: Tale Projects API
  slug: tale-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-projects-api-openapi.yml
- filename: tale-dev-runs-api-openapi.yml
  format: yaml
  label: Tale Runs API
  slug: tale-dev-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-runs-api-openapi.yml
- filename: tale-dev-skills-api-openapi.yml
  format: yaml
  label: Tale Skills API
  slug: tale-dev-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-skills-api-openapi.yml
- filename: tale-dev-tasks-api-openapi.yml
  format: yaml
  label: Tale Tasks API
  slug: tale-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-tasks-api-openapi.yml
- filename: tale-dev-threads-api-openapi.yml
  format: yaml
  label: Tale Threads API
  slug: tale-dev-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-threads-api-openapi.yml
- filename: tale-dev-websites-api-openapi.yml
  format: yaml
  label: Tale Websites API
  slug: tale-dev-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tale-dev/openapi/tale-dev-websites-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated systems, bots, or scrapers to access the Website without our prior written consent, except for standard search engine indexing.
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
    llms_txt_url: https://tale.dev/llms.txt
    x-probed: https://tale.dev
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
name: Tale
provenance_date: '2026-11-10'
provider_name: Tale
provider_slug: tale-dev
slug: tale-dev-ai-preferences
source_date: '2026-11-10'
source_filename: tale-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tale.dev/legal/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Tale\naid: tale-dev\nurl: https://tale.dev/legal/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated systems, bots, or scrapers to access the Website without our prior written consent, except\n    for standard search engine indexing.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://tale.dev/llms.txt\n  x-probed: https://tale.dev\n"
source_yaml_url: https://artifacts.apis.io/tale-dev/ai-preferences/tale-dev-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Tale's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Agents
- Automation
- Knowledge Management
- MCP
- Open Source
- Self-Hosted
---
