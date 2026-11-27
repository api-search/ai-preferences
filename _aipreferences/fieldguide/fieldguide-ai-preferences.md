---
api_specs:
- filename: fieldguide-comments-api-openapi.yml
  format: yaml
  label: Fieldguide Comments API
  slug: fieldguide-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-comments-api-openapi.yml
- filename: fieldguide-companies-api-openapi.yml
  format: yaml
  label: Fieldguide Companies API
  slug: fieldguide-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-companies-api-openapi.yml
- filename: fieldguide-controls-api-openapi.yml
  format: yaml
  label: Fieldguide Controls API
  slug: fieldguide-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-controls-api-openapi.yml
- filename: fieldguide-engagements-api-openapi.yml
  format: yaml
  label: Fieldguide Engagements API
  slug: fieldguide-engagements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-engagements-api-openapi.yml
- filename: fieldguide-files-api-openapi.yml
  format: yaml
  label: Fieldguide Files API
  slug: fieldguide-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-files-api-openapi.yml
- filename: fieldguide-insights-api-openapi.yml
  format: yaml
  label: Fieldguide Insights API
  slug: fieldguide-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-insights-api-openapi.yml
- filename: fieldguide-jobs-api-openapi.yml
  format: yaml
  label: Fieldguide Jobs API
  slug: fieldguide-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-jobs-api-openapi.yml
- filename: fieldguide-milestones-api-openapi.yml
  format: yaml
  label: Fieldguide Milestones API
  slug: fieldguide-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-milestones-api-openapi.yml
- filename: fieldguide-requests-api-openapi.yml
  format: yaml
  label: Fieldguide Requests API
  slug: fieldguide-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-requests-api-openapi.yml
- filename: fieldguide-sheet-columns-api-openapi.yml
  format: yaml
  label: Fieldguide Sheet Columns API
  slug: fieldguide-sheet-columns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-sheet-columns-api-openapi.yml
- filename: fieldguide-sheet-rows-api-openapi.yml
  format: yaml
  label: Fieldguide Sheet Rows API
  slug: fieldguide-sheet-rows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-sheet-rows-api-openapi.yml
- filename: fieldguide-sheets-api-openapi.yml
  format: yaml
  label: Fieldguide Sheets API
  slug: fieldguide-sheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-sheets-api-openapi.yml
- filename: fieldguide-users-api-openapi.yml
  format: yaml
  label: Fieldguide Users API
  slug: fieldguide-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-users-api-openapi.yml
- filename: fieldguide-webhooks-api-openapi.yml
  format: yaml
  label: Fieldguide Webhooks API
  slug: fieldguide-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-webhooks-api-openapi.yml
- filename: fieldguide-scopes-api-openapi.yml
  format: yaml
  label: Fieldguide Scopes API
  slug: fieldguide-scopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-scopes-api-openapi.yml
- filename: fieldguide-token-api-openapi.yml
  format: yaml
  label: Fieldguide Token API
  slug: fieldguide-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldguide/openapi/fieldguide-token-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not access the Services through automated or non-human means, whether through a bot, script or otherwise
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: if you access or use any AI features of the Services, you are subject to and shall comply with the AI Supplemental Terms
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.fieldguide.io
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
name: Fieldguide
provenance_date: '2026-11-09'
provider_name: Fieldguide
provider_slug: fieldguide
slug: fieldguide-ai-preferences
source_date: '2026-11-09'
source_filename: fieldguide-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.fieldguide.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fieldguide\naid: fieldguide\nurl: https://www.fieldguide.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: if you access or use any AI features of the Services, you are subject to and shall comply with the AI Supplemental\n    Terms\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses\nagent_actions:\n  stance: prohibited\n  text: you will not access the Services through automated or non-human means, whether through a bot, script\
  \ or\n    otherwise\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.fieldguide.io\n"
source_yaml_url: https://artifacts.apis.io/fieldguide/ai-preferences/fieldguide-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
summary_line: 2 quoted statements, read from Fieldguide's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Audit
- Advisory
- Accounting
- Compliance
- Risk Management
- Engagement Management
- Artificial Intelligence
- Agents
- Webhook
---
