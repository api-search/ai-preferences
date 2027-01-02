---
api_specs:
- filename: celigo-webhook-listeners-asyncapi.yml
  format: yaml
  label: Celigo integrator.io Webhook Listeners
  slug: celigo-webhook-listeners
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/celigo/refs/heads/main/asyncapi/celigo-webhook-listeners-asyncapi.yml
- filename: celigo-connections-api-openapi.yml
  format: yaml
  label: Celigo Connections API
  slug: celigo-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-connections-api-openapi.yml
- filename: celigo-exports-api-openapi.yml
  format: yaml
  label: Celigo Exports API
  slug: celigo-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-exports-api-openapi.yml
- filename: celigo-flows-api-openapi.yml
  format: yaml
  label: Celigo Flows API
  slug: celigo-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-flows-api-openapi.yml
- filename: celigo-iclients-api-openapi.yml
  format: yaml
  label: Celigo iClients API
  slug: celigo-iclients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-iclients-api-openapi.yml
- filename: celigo-imports-api-openapi.yml
  format: yaml
  label: Celigo Imports API
  slug: celigo-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-imports-api-openapi.yml
- filename: celigo-integrations-api-openapi.yml
  format: yaml
  label: Celigo Integrations API
  slug: celigo-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-integrations-api-openapi.yml
- filename: celigo-jobs-api-openapi.yml
  format: yaml
  label: Celigo Jobs API
  slug: celigo-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-jobs-api-openapi.yml
- filename: celigo-licenses-api-openapi.yml
  format: yaml
  label: Celigo Licenses API
  slug: celigo-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-licenses-api-openapi.yml
- filename: celigo-state-api-openapi.yml
  format: yaml
  label: Celigo State API
  slug: celigo-state-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/celigo/openapi/celigo-state-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: conditional
    text: accounts setup for system use are permitted so long as secure credential management is in place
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
    llms_txt_url: https://www.celigo.com/llms.txt
    x-probed: https://celigo.com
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
name: Celigo
provenance_date: '2026-11-09'
provider_name: Celigo
provider_slug: celigo
slug: celigo-ai-preferences
source_date: '2026-11-09'
source_filename: celigo-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.celigo.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Celigo\naid: celigo\nurl: https://www.celigo.com/terms-of-service/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: conditional\n  text: accounts setup for system use are permitted so long as secure credential management is in place\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.celigo.com/llms.txt\n  x-probed:\
  \ https://celigo.com\n"
source_yaml_url: https://artifacts.apis.io/celigo/ai-preferences/celigo-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from Celigo's own page on 2026-11-09.
synthetic: false
tags:
- API Management
- Automation
- Data Integration
- Integration
- iPaaS
- Workflows
---
