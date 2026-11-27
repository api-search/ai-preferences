---
api_specs:
- filename: plinth-us-grants-data-analyze-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Analyze API
  slug: plinth-us-grants-data-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-analyze-api-openapi.yml
- filename: plinth-us-grants-data-grants-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Grants API
  slug: plinth-us-grants-data-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-grants-api-openapi.yml
- filename: plinth-us-grants-data-organizations-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Organizations API
  slug: plinth-us-grants-data-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-organizations-api-openapi.yml
- filename: plinth-us-grants-data-resolve-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Resolve API
  slug: plinth-us-grants-data-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-resolve-api-openapi.yml
- filename: plinth-us-grants-data-sql-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data SQL API
  slug: plinth-us-grants-data-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-sql-api-openapi.yml
- filename: plinth-us-grants-data-pulse-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Pulse API
  slug: plinth-us-grants-data-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-pulse-api-openapi.yml
- filename: plinth-us-grants-data-batch-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Batch API
  slug: plinth-us-grants-data-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-batch-api-openapi.yml
- filename: plinth-us-grants-data-credentials-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Credentials API
  slug: plinth-us-grants-data-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-credentials-api-openapi.yml
- filename: plinth-us-grants-data-meta-api-openapi.yml
  format: yaml
  label: Plinth US Grants Data Meta API
  slug: plinth-us-grants-data-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plinth-us-grants-data/openapi/plinth-us-grants-data-meta-api-openapi.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: If you abuse the API or make excessive requests, we can suspend your API access.
  agent_onboarding:
    stance: prohibited
    text: Accounts set up by bots or other automated methods aren't allowed.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You're responsible for reviewing them before you rely on them, and for any decisions you make using them.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.useplinth.com/llms.txt
    x-probed: https://www.useplinth.com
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
name: Plinth US Grants Data
provenance_date: '2026-11-10'
provider_name: Plinth US Grants Data
provider_slug: plinth-us-grants-data
slug: plinth-us-grants-data-ai-preferences
source_date: '2026-11-10'
source_filename: plinth-us-grants-data-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.useplinth.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Plinth US Grants Data\naid: plinth-us-grants-data\nurl: https://www.useplinth.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You're responsible for reviewing them before you rely on them, and for any decisions you make using them.\nagent_onboarding:\n  stance: prohibited\n  text: Accounts set up by bots or other automated methods aren't allowed.\nagent_actions:\n  stance: conditional\n  text: If you abuse the API or make excessive requests, we can suspend your API access.\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.useplinth.com/llms.txt\n  x-probed: https://www.useplinth.com\n"
source_yaml_url: https://artifacts.apis.io/plinth-us-grants-data/ai-preferences/plinth-us-grants-data-ai-preferences.yml
stated_fields:
- ai_use
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Plinth US Grants Data's own page on 2026-11-10.
synthetic: false
tags:
- Philanthropy
- Grants
- Non-Profit
- Foundations
- IRS 990
- Open Data
- Government Spending
- Research
- Agents
- REST
- JSON
- MCP
- SQL
---
