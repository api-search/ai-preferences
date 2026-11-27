---
api_specs:
- filename: weld-connection-bridge-api-openapi.yml
  format: yaml
  label: Weld Connection Bridge API
  slug: weld-connection-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weld/openapi/weld-connection-bridge-api-openapi.yml
- filename: weld-connections-api-openapi.yml
  format: yaml
  label: Weld Connections API
  slug: weld-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weld/openapi/weld-connections-api-openapi.yml
- filename: weld-custom-reports-api-openapi.yml
  format: yaml
  label: Weld Custom Reports API
  slug: weld-custom-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weld/openapi/weld-custom-reports-api-openapi.yml
- filename: weld-elt-stream-runs-api-openapi.yml
  format: yaml
  label: Weld ELT Stream Runs API
  slug: weld-elt-stream-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weld/openapi/weld-elt-stream-runs-api-openapi.yml
- filename: weld-elt-streams-api-openapi.yml
  format: yaml
  label: Weld ELT Streams API
  slug: weld-elt-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weld/openapi/weld-elt-streams-api-openapi.yml
- filename: weld-elt-syncs-api-openapi.yml
  format: yaml
  label: Weld ELT Syncs API
  slug: weld-elt-syncs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weld/openapi/weld-elt-syncs-api-openapi.yml
- filename: weld-integrations-api-openapi.yml
  format: yaml
  label: Weld Integrations API
  slug: weld-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weld/openapi/weld-integrations-api-openapi.yml
- filename: weld-orchestration-runs-api-openapi.yml
  format: yaml
  label: Weld Orchestration Runs API
  slug: weld-orchestration-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weld/openapi/weld-orchestration-runs-api-openapi.yml
- filename: weld-orchestrations-api-openapi.yml
  format: yaml
  label: Weld Orchestrations API
  slug: weld-orchestrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weld/openapi/weld-orchestrations-api-openapi.yml
- filename: weld-reverse-etl-failed-records-api-openapi.yml
  format: yaml
  label: Weld Reverse ETL Failed Records API
  slug: weld-reverse-etl-failed-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weld/openapi/weld-reverse-etl-failed-records-api-openapi.yml
- filename: weld-reverse-etl-sync-runs-api-openapi.yml
  format: yaml
  label: Weld Reverse ETL Sync Runs API
  slug: weld-reverse-etl-sync-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weld/openapi/weld-reverse-etl-sync-runs-api-openapi.yml
- filename: weld-reverse-etl-syncs-api-openapi.yml
  format: yaml
  label: Weld Reverse ETL Syncs API
  slug: weld-reverse-etl-syncs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weld/openapi/weld-reverse-etl-syncs-api-openapi.yml
- filename: weld-transforms-api-openapi.yml
  format: yaml
  label: Weld Transforms API
  slug: weld-transforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weld/openapi/weld-transforms-api-openapi.yml
claim_count: 2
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://weld.app
  train_ai:
    stance: prohibited
    text: We do not use Your data, including Your inputs to and outputs from the AI features of the Services, to train or improve artificial intelligence or machine learning models.
  train_genai:
    stance: prohibited
    text: We do not use Your data, including Your inputs to and outputs from the AI features of the Services, to train or improve artificial intelligence or machine learning models.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Weld
provenance_date: '2026-11-10'
provider_name: Weld
provider_slug: weld
slug: weld-ai-preferences
source_date: '2026-11-10'
source_filename: weld-ai-preferences.yml
source_heading: AI Preferences
source_page: https://weld.app/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Weld\naid: weld\nurl: https://weld.app/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: We do not use Your data, including Your inputs to and outputs from the AI features of the Services, to train\n    or improve artificial intelligence or machine learning models.\ntrain_genai:\n  stance: prohibited\n  text: We do not use Your data, including Your inputs to and outputs from the AI features of the Services, to train\n    or improve artificial intelligence or machine learning models.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://weld.app\n"
source_yaml_url: https://artifacts.apis.io/weld/ai-preferences/weld-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
summary_line: 2 quoted statements, read from Weld's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data
- ETL
- ELT
- Reverse ETL
- Data Pipeline
- Data Integration
- Change Data Capture
- Transformation
- Analytics
- MCP
- AI Agents
---
