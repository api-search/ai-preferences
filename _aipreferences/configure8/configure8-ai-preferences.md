---
api_specs:
- filename: configure8-catalog-entities-api-openapi.yml
  format: yaml
  label: Configure8 Catalog Entities API
  slug: configure8-catalog-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-catalog-entities-api-openapi.yml
- filename: configure8-catalog-relations-api-openapi.yml
  format: yaml
  label: Configure8 Catalog Relations API
  slug: configure8-catalog-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-catalog-relations-api-openapi.yml
- filename: configure8-deployments-api-openapi.yml
  format: yaml
  label: Configure8 Deployments API
  slug: configure8-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-deployments-api-openapi.yml
- filename: configure8-scorecards-api-openapi.yml
  format: yaml
  label: Configure8 Scorecards API
  slug: configure8-scorecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-scorecards-api-openapi.yml
- filename: configure8-users-api-openapi.yml
  format: yaml
  label: Configure8 Users API
  slug: configure8-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-users-api-openapi.yml
- filename: configure8-catalog-entity-api-openapi.yml
  format: yaml
  label: Configure8 Catalog Entity API
  slug: configure8-catalog-entity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-catalog-entity-api-openapi.yml
- filename: configure8-catalog-entity-batch-api-openapi.yml
  format: yaml
  label: Configure8 Catalog Entity Batch API
  slug: configure8-catalog-entity-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-catalog-entity-batch-api-openapi.yml
- filename: configure8-catalog-entity-metadata-api-openapi.yml
  format: yaml
  label: Configure8 Catalog Entity Metadata API
  slug: configure8-catalog-entity-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-catalog-entity-metadata-api-openapi.yml
- filename: configure8-catalog-relation-api-openapi.yml
  format: yaml
  label: Configure8 Catalog Relation API
  slug: configure8-catalog-relation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-catalog-relation-api-openapi.yml
- filename: configure8-credential-api-openapi.yml
  format: yaml
  label: Configure8 Credential API
  slug: configure8-credential-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-credential-api-openapi.yml
- filename: configure8-deployment-api-openapi.yml
  format: yaml
  label: Configure8 Deployment API
  slug: configure8-deployment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-deployment-api-openapi.yml
- filename: configure8-module-settings-api-openapi.yml
  format: yaml
  label: Configure8 Module Settings API
  slug: configure8-module-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-module-settings-api-openapi.yml
- filename: configure8-private-scim-api-openapi.yml
  format: yaml
  label: Configure8 Private SCIM API
  slug: configure8-private-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-private-scim-api-openapi.yml
- filename: configure8-scim-api-openapi.yml
  format: yaml
  label: Configure8 SCIM API
  slug: configure8-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-scim-api-openapi.yml
- filename: configure8-scorecard-api-openapi.yml
  format: yaml
  label: Configure8 Scorecard API
  slug: configure8-scorecard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-scorecard-api-openapi.yml
- filename: configure8-sync-api-openapi.yml
  format: yaml
  label: Configure8 Sync API
  slug: configure8-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-sync-api-openapi.yml
- filename: configure8-templates-api-openapi.yml
  format: yaml
  label: Configure8 Templates API
  slug: configure8-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/configure8/openapi/configure8-templates-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (s) attempt to access or search the Services or download content from the Services through the use of any engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or the like) other than the software, interfaces and/or search agents provided by configure8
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
    content_signals: true
    llms_txt_url: null
    x-probed: https://www.configure8.io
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
name: Configure8
provenance_date: '2026-11-09'
provider_name: Configure8
provider_slug: configure8
slug: configure8-ai-preferences
source_date: '2026-11-09'
source_filename: configure8-ai-preferences.yml
source_heading: AI Preferences
source_page: https://configure8.io/tos.pdf
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Configure8\naid: configure8\nurl: https://configure8.io/tos.pdf\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (s) attempt to access or search the Services or download content from the Services through the use of any\n    engine, software, tool, agent, device or mechanism (including spiders, robots, crawlers, data mining tools or\n    the like) other than the software, interfaces\
  \ and/or search agents provided by configure8\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.configure8.io\n"
source_yaml_url: https://artifacts.apis.io/configure8/ai-preferences/configure8-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Configure8's own page on 2026-11-09.
synthetic: false
tags:
- Catalog
- Cloud Cost
- Developer Experience
- DevOps
- Internal Developer Portal
- Platform Engineering
- Scorecards
- Self-Service
- Service Catalog
- SRE
- Developer Portal
---
