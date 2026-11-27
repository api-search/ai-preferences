---
api_specs:
- filename: quickbase-apps-api-openapi.yml
  format: yaml
  label: Quickbase Apps API
  slug: quickbase-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-apps-api-openapi.yml
- filename: quickbase-audit-api-openapi.yml
  format: yaml
  label: Quickbase Audit API
  slug: quickbase-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-audit-api-openapi.yml
- filename: quickbase-auth-api-openapi.yml
  format: yaml
  label: Quickbase Auth API
  slug: quickbase-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-auth-api-openapi.yml
- filename: quickbase-document-templates-api-openapi.yml
  format: yaml
  label: Quickbase Document Templates API
  slug: quickbase-document-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-document-templates-api-openapi.yml
- filename: quickbase-fields-api-openapi.yml
  format: yaml
  label: Quickbase Fields API
  slug: quickbase-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-fields-api-openapi.yml
- filename: quickbase-files-api-openapi.yml
  format: yaml
  label: Quickbase Files API
  slug: quickbase-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-files-api-openapi.yml
- filename: quickbase-formulas-api-openapi.yml
  format: yaml
  label: Quickbase Formulas API
  slug: quickbase-formulas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-formulas-api-openapi.yml
- filename: quickbase-groups-api-openapi.yml
  format: yaml
  label: Quickbase Groups API
  slug: quickbase-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-groups-api-openapi.yml
- filename: quickbase-platform-analytics-api-openapi.yml
  format: yaml
  label: Quickbase Platform Analytics API
  slug: quickbase-platform-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-platform-analytics-api-openapi.yml
- filename: quickbase-records-api-openapi.yml
  format: yaml
  label: Quickbase Records API
  slug: quickbase-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-records-api-openapi.yml
- filename: quickbase-reports-api-openapi.yml
  format: yaml
  label: Quickbase Reports API
  slug: quickbase-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-reports-api-openapi.yml
- filename: quickbase-solutions-api-openapi.yml
  format: yaml
  label: Quickbase Solutions API
  slug: quickbase-solutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-solutions-api-openapi.yml
- filename: quickbase-tables-api-openapi.yml
  format: yaml
  label: Quickbase Tables API
  slug: quickbase-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-tables-api-openapi.yml
- filename: quickbase-trustees-api-openapi.yml
  format: yaml
  label: Quickbase Trustees API
  slug: quickbase-trustees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-trustees-api-openapi.yml
- filename: quickbase-users-api-openapi.yml
  format: yaml
  label: Quickbase Users API
  slug: quickbase-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-users-api-openapi.yml
- filename: quickbase-user-token-api-openapi.yml
  format: yaml
  label: Quickbase User Token API
  slug: quickbase-user-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickbase/openapi/quickbase-user-token-api-openapi.yml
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
    stance: allowed
    text: grants Customer a limited, non-exclusive, non-transferable, revocable, subscription to remotely access and use the AI Tools in connection with Customer Applications
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.quickbase.com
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
name: Quickbase
provenance_date: '2026-11-10'
provider_name: Quickbase
provider_slug: quickbase
slug: quickbase-ai-preferences
source_date: '2026-11-10'
source_filename: quickbase-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.quickbase.com/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Quickbase\naid: quickbase\nurl: https://www.quickbase.com/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: grants Customer a limited, non-exclusive, non-transferable, revocable, subscription to remotely access and\n    use the AI Tools in connection with Customer Applications\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n \
  \ content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.quickbase.com\n"
source_yaml_url: https://artifacts.apis.io/quickbase/ai-preferences/quickbase-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Quickbase's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Low-Code
- No-Code
- Application Development
- Project Management
- Workflow Automation
- Database
---
