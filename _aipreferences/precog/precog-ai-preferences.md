---
api_specs:
- filename: precog-admin-api-openapi.yml
  format: yaml
  label: Precog Admin API
  slug: precog-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precog/openapi/precog-admin-api-openapi.yml
- filename: precog-data-model-api-openapi.yml
  format: yaml
  label: Precog Data Model API
  slug: precog-data-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precog/openapi/precog-data-model-api-openapi.yml
- filename: precog-datasets-api-openapi.yml
  format: yaml
  label: Precog Datasets API
  slug: precog-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precog/openapi/precog-datasets-api-openapi.yml
- filename: precog-destinations-api-openapi.yml
  format: yaml
  label: Precog Destinations API
  slug: precog-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precog/openapi/precog-destinations-api-openapi.yml
- filename: precog-issues-api-openapi.yml
  format: yaml
  label: Precog Issues API
  slug: precog-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precog/openapi/precog-issues-api-openapi.yml
- filename: precog-kinds-api-openapi.yml
  format: yaml
  label: Precog Kinds API
  slug: precog-kinds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precog/openapi/precog-kinds-api-openapi.yml
- filename: precog-loads-api-openapi.yml
  format: yaml
  label: Precog Loads API
  slug: precog-loads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precog/openapi/precog-loads-api-openapi.yml
- filename: precog-log-api-openapi.yml
  format: yaml
  label: Precog Log API
  slug: precog-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precog/openapi/precog-log-api-openapi.yml
- filename: precog-pipelines-api-openapi.yml
  format: yaml
  label: Precog Pipelines API
  slug: precog-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precog/openapi/precog-pipelines-api-openapi.yml
- filename: precog-semantic-model-api-openapi.yml
  format: yaml
  label: Precog Semantic Model API
  slug: precog-semantic-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precog/openapi/precog-semantic-model-api-openapi.yml
- filename: precog-sources-api-openapi.yml
  format: yaml
  label: Precog Sources API
  slug: precog-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precog/openapi/precog-sources-api-openapi.yml
- filename: precog-stripe-api-openapi.yml
  format: yaml
  label: Precog Stripe API
  slug: precog-stripe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precog/openapi/precog-stripe-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automated scripts to collect information from or otherwise interact with the Precog Software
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
    x-probed: https://precog.com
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
name: Precog
provenance_date: '2026-11-10'
provider_name: Precog
provider_slug: precog
slug: precog-ai-preferences
source_date: '2026-11-10'
source_filename: precog-ai-preferences.yml
source_heading: AI Preferences
source_page: https://studio.precog.cloud/docs/current/trust-and-security/end-user-license-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Precog\naid: precog\nurl: https://studio.precog.cloud/docs/current/trust-and-security/end-user-license-agreement\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use automated scripts to collect information from or otherwise interact with the Precog Software\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ null\n  x-probed: https://precog.com\n"
source_yaml_url: https://artifacts.apis.io/precog/ai-preferences/precog-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Precog's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Data Integration
- ETL
- Artificial Intelligence
- Semantic Layer
- MCP
- Data Pipeline
- Analytics
- Enterprise
---
