---
api_specs:
- filename: microsoft-sql-server-azure-sql-databases-api-openapi.yml
  format: yaml
  label: Microsoft SQL Server Azure SQL Databases API
  slug: microsoft-sql-server-azure-sql-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-sql-server/openapi/microsoft-sql-server-azure-sql-databases-api-openapi.yml
- filename: microsoft-sql-server-azure-sql-servers-api-openapi.yml
  format: yaml
  label: Microsoft SQL Server Azure SQL Servers API
  slug: microsoft-sql-server-azure-sql-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-sql-server/openapi/microsoft-sql-server-azure-sql-servers-api-openapi.yml
- filename: microsoft-sql-server-data-api-builder-api-openapi.yml
  format: yaml
  label: Microsoft SQL Server Data API Builder API
  slug: microsoft-sql-server-data-api-builder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-sql-server/openapi/microsoft-sql-server-data-api-builder-api-openapi.yml
- filename: microsoft-sql-server-databases-api-openapi.yml
  format: yaml
  label: Microsoft SQL Server Databases API
  slug: microsoft-sql-server-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-sql-server/openapi/microsoft-sql-server-databases-api-openapi.yml
- filename: microsoft-sql-server-managedinstances-api-openapi.yml
  format: yaml
  label: Microsoft SQL Server Managed Instances API
  slug: microsoft-sql-server-managedinstances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-sql-server/openapi/microsoft-sql-server-managedinstances-api-openapi.yml
- filename: microsoft-sql-server-servers-api-openapi.yml
  format: yaml
  label: Microsoft SQL Server Servers API
  slug: microsoft-sql-server-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/microsoft-sql-server/openapi/microsoft-sql-server-servers-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the AI services.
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
    x-probed: https://www.microsoft.com
  train_ai:
    stance: prohibited
    text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or indirectly) any other AI service.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Microsoft SQL Server
provenance_date: '2026-11-10'
provider_name: Microsoft SQL Server
provider_slug: microsoft-sql-server
slug: microsoft-sql-server-ai-preferences
source_date: '2026-11-10'
source_filename: microsoft-sql-server-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.microsoft.com/en-us/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Microsoft SQL Server\naid: microsoft-sql-server\nurl: https://www.microsoft.com/en-us/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not use the AI services, or data from the AI services, to create, train, or improve (directly or\n    indirectly) any other AI service.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not use web scraping, web harvesting, or web data extraction methods to extract data from the AI\n\
  \    services.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.microsoft.com\n"
source_yaml_url: https://artifacts.apis.io/microsoft-sql-server/ai-preferences/microsoft-sql-server-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Microsoft SQL Server's own page on 2026-11-10.
synthetic: false
tags:
- Cloud
- Data Management
- Database
- Enterprise
- Relational Database
- SQL
---
