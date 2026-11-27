---
api_specs:
- filename: knit-departments-api-openapi.yml
  format: yaml
  label: Knit Departments API
  slug: knit-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knit/openapi/knit-departments-api-openapi.yml
- filename: knit-employees-api-openapi.yml
  format: yaml
  label: Knit Employees API
  slug: knit-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knit/openapi/knit-employees-api-openapi.yml
- filename: knit-integrations-api-openapi.yml
  format: yaml
  label: Knit Integrations API
  slug: knit-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knit/openapi/knit-integrations-api-openapi.yml
- filename: knit-jobs-api-openapi.yml
  format: yaml
  label: Knit Jobs API
  slug: knit-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knit/openapi/knit-jobs-api-openapi.yml
- filename: knit-locations-api-openapi.yml
  format: yaml
  label: Knit Locations API
  slug: knit-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knit/openapi/knit-locations-api-openapi.yml
- filename: knit-syncs-api-openapi.yml
  format: yaml
  label: Knit Syncs API
  slug: knit-syncs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knit/openapi/knit-syncs-api-openapi.yml
- filename: knit-time-off-api-openapi.yml
  format: yaml
  label: Knit Time Off API
  slug: knit-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knit/openapi/knit-time-off-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: 'Where Customer uses the Products (including LLM Tools, MCP Servers, or the AI Agent & Workflow Builder) to automate actions on Third-Party Platforms, Customer is solely responsible for: the configuration and scope of permissions granted to automated workflows'
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: Customer is solely responsible for evaluating the fitness of any AI output before acting on it
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://getknit.dev/llms.txt
    x-probed: https://www.getknit.dev
  train_ai:
    stance: conditional
    text: Knit may collect and use aggregated, anonymized Usage Data to develop, improve, support, and operate Knit’s products and services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Knit
provenance_date: '2026-11-09'
provider_name: Knit
provider_slug: knit
slug: knit-ai-preferences
source_date: '2026-11-09'
source_filename: knit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://getknit.dev/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Knit\naid: knit\nurl: https://getknit.dev/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Knit may collect and use aggregated, anonymized Usage Data to develop, improve, support, and operate Knit’s\n    products and services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: Customer is solely responsible for evaluating the fitness of any AI output before acting on it\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: 'Where Customer uses the Products (including LLM Tools, MCP Servers, or the\
  \ AI Agent & Workflow Builder)\n    to automate actions on Third-Party Platforms, Customer is solely responsible for: the configuration and scope\n    of permissions granted to automated workflows'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://getknit.dev/llms.txt\n  x-probed: https://www.getknit.dev\n"
source_yaml_url: https://artifacts.apis.io/knit/ai-preferences/knit-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Knit's own page on 2026-11-09.
synthetic: false
tags:
- B2B
- HR Integrations
- HRIS
- Unified API
- Integration Platform
- API Management
- iPaaS
- Automation
- SaaS Integration
- AI Agents
---
