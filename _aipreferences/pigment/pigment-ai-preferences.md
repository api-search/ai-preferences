---
api_specs:
- filename: pigment-blocksapi-api-openapi.yml
  format: yaml
  label: Pigment BlocksApi API
  slug: pigment-blocksapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-blocksapi-api-openapi.yml
- filename: pigment-export-api-openapi.yml
  format: yaml
  label: Pigment Export API
  slug: pigment-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-export-api-openapi.yml
- filename: pigment-exportv1-api-openapi.yml
  format: yaml
  label: Pigment ExportV1 API
  slug: pigment-exportv1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-exportv1-api-openapi.yml
- filename: pigment-importconfigurationapi-api-openapi.yml
  format: yaml
  label: Pigment ImportConfigurationApi API
  slug: pigment-importconfigurationapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-importconfigurationapi-api-openapi.yml
- filename: pigment-importv1-api-openapi.yml
  format: yaml
  label: Pigment ImportV1 API
  slug: pigment-importv1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-importv1-api-openapi.yml
- filename: pigment-viewapi-api-openapi.yml
  format: yaml
  label: Pigment ViewApi API
  slug: pigment-viewapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-viewapi-api-openapi.yml
- filename: pigment-application-api-api-openapi.yml
  format: yaml
  label: Pigment Application API
  slug: pigment-application-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-application-api-api-openapi.yml
- filename: pigment-import-api-api-openapi.yml
  format: yaml
  label: Pigment Import API
  slug: pigment-import-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pigment/openapi/pigment-import-api-api-openapi.yml
claim_count: 1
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
    text: You acknowledge that in the event You use any AI Features, terms set out in the AI Addendum will apply.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.pigment.com/llms.txt
    x-probed: https://www.pigment.com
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
name: Pigment
provenance_date: '2026-11-10'
provider_name: Pigment
provider_slug: pigment
slug: pigment-ai-preferences
source_date: '2026-11-10'
source_filename: pigment-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.pigment.com/msa/online-master-services-agreement
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Pigment\naid: pigment\nurl: https://www.pigment.com/msa/online-master-services-agreement\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You acknowledge that in the event You use any AI Features, terms set out in the AI Addendum will apply.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.pigment.com/llms.txt\n\
  \  x-probed: https://www.pigment.com\n"
source_yaml_url: https://artifacts.apis.io/pigment/ai-preferences/pigment-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Pigment's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Enterprise Software
- Business Planning
- Financial Planning
- FP&A
- Analytics
- EPM
- Data Integration
- MCP
- SCIM
- Data Platform
- Visualization
- Collaboration
---
