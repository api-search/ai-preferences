---
api_specs:
- filename: power-query-items-api-openapi.yml
  format: yaml
  label: Power Query Items API
  slug: power-query-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/power-query/openapi/power-query-items-api-openapi.yml
- filename: power-query-background-jobs-api-openapi.yml
  format: yaml
  label: Power Query Background Jobs API
  slug: power-query-background-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/power-query/openapi/power-query-background-jobs-api-openapi.yml
- filename: power-query-query-execution-api-openapi.yml
  format: yaml
  label: Power Query Query Execution API
  slug: power-query-query-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/power-query/openapi/power-query-query-execution-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Don’t circumvent any restrictions on access to, usage, or availability of the Services (e.g., attempting to “jailbreak” an AI system or impermissible scraping).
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
    aipref_header: null
    content_signals: null
    llms_txt_url: null
    x-probed: https://powerquery.microsoft.com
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
name: Power Query
provenance_date: '2026-11-10'
provider_name: Power Query
provider_slug: power-query
slug: power-query-ai-preferences
source_date: '2026-11-10'
source_filename: power-query-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.microsoft.com/en-us/servicesagreement/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Power Query\naid: power-query\nurl: https://www.microsoft.com/en-us/servicesagreement/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Don’t circumvent any restrictions on access to, usage, or availability of the Services (e.g., attempting\n    to “jailbreak” an AI system or impermissible scraping).\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://powerquery.microsoft.com\n"
source_yaml_url: https://artifacts.apis.io/power-query/ai-preferences/power-query-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Power Query's own page on 2026-11-10.
synthetic: false
tags:
- Business Intelligence
- Data Integration
- Data Transformation
- ETL
- Microsoft
- Microsoft Fabric
- Power BI
- Dataflows
- M Language
- Data Connectors
- Self-Service ETL
---
