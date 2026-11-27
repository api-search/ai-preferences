---
api_specs:
- filename: tinycommand-account-openapi-generated.yml
  format: yaml
  label: TinyCommand Account & Workspace 9 articles Manage your workspace, team members, credits, bil API
  slug: account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinycommand/openapi/_ae-authored/tinycommand-account-openapi-generated.yml
- filename: tinycommand-core-openapi-generated.yml
  format: yaml
  label: TinyCommand core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinycommand/openapi/_ae-authored/tinycommand-core-openapi-generated.yml
- filename: tinycommand-mcp-openapi-generated.yml
  format: yaml
  label: TinyCommand MCP Server 9 articles Drive your Tiny Command workspace from Claude Desktop, Cur API
  slug: mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinycommand/openapi/_ae-authored/tinycommand-mcp-openapi-generated.yml
- filename: tinycommand-tables-openapi-generated.yml
  format: yaml
  label: TinyCommand TinyTables 40 articles Spreadsheet-database hybrid, with 37 column types, six vi API
  slug: tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinycommand/openapi/_ae-authored/tinycommand-tables-openapi-generated.yml
- filename: tinycommand-workflows-openapi-generated.yml
  format: yaml
  label: TinyCommand TinyWorkflows 96 articles Visual automation builder. Connect apps, add logic, an API
  slug: workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinycommand/openapi/_ae-authored/tinycommand-workflows-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Scrape, crawl, or harvest data from the Service or from third parties in a manner that violates their terms, rate limits, or applicable law
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Service allows you to collect data, automate processes, manage records, connect to third-party applications, and use automated and AI-assisted processing features.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://tinycommand.com/llms.txt
    x-probed: https://tinycommand.com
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
name: TinyCommand
provenance_date: '2026-11-10'
provider_name: TinyCommand
provider_slug: tinycommand
slug: tinycommand-ai-preferences
source_date: '2026-11-10'
source_filename: tinycommand-ai-preferences.yml
source_heading: AI Preferences
source_page: https://tinycommand.com/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TinyCommand\naid: tinycommand\nurl: https://tinycommand.com/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Service allows you to collect data, automate processes, manage records, connect to third-party applications,\n    and use automated and AI-assisted processing features.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Scrape, crawl, or harvest data from the Service or from third parties in a manner that violates their terms,\n\
  \    rate limits, or applicable law\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://tinycommand.com/llms.txt\n  x-probed: https://tinycommand.com\n"
source_yaml_url: https://artifacts.apis.io/tinycommand/ai-preferences/tinycommand-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from TinyCommand's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Recruiting
- Automation
- Software-as-a-Service
- Artificial Intelligence
---
