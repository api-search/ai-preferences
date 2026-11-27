---
api_specs:
- filename: v12-documents-api-openapi.yml
  format: yaml
  label: V12 Documents API
  slug: v12-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v12/openapi/v12-documents-api-openapi.yml
- filename: v12-findings-api-openapi.yml
  format: yaml
  label: V12 Findings API
  slug: v12-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v12/openapi/v12-findings-api-openapi.yml
- filename: v12-me-api-openapi.yml
  format: yaml
  label: V12 Me API
  slug: v12-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v12/openapi/v12-me-api-openapi.yml
- filename: v12-members-api-openapi.yml
  format: yaml
  label: V12 Members API
  slug: v12-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v12/openapi/v12-members-api-openapi.yml
- filename: v12-repositories-api-openapi.yml
  format: yaml
  label: V12 Repositories API
  slug: v12-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v12/openapi/v12-repositories-api-openapi.yml
- filename: v12-runs-api-openapi.yml
  format: yaml
  label: V12 Runs API
  slug: v12-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v12/openapi/v12-runs-api-openapi.yml
- filename: v12-steers-api-openapi.yml
  format: yaml
  label: V12 Steers API
  slug: v12-steers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/v12/openapi/v12-steers-api-openapi.yml
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Customer may allow software agents, developer tools, CI/CD systems, or other applications to use the Service through a token, API, MCP connection, or integration.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: When Customer enables Autopilot, a scheduled review, an API or MCP token, or another automation that can start work, Customer authorizes the Service to consume credits without a separate approval for each run.
  ai_use:
    stance: allowed
    text: The Service uses automated systems, including artificial intelligence, to analyze software and related material for security issues.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://v12.sh/llms.txt
    x-probed: https://v12.sh
  train_ai:
    stance: conditional
    text: V12 WILL NOT USE RAW, NONPUBLIC CUSTOMER MATERIALS OR RESULTS TO TRAIN ANY AI MODEL, UNLESS CUSTOMER EXPRESSLY AGREES TO THAT USE.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: V12
provenance_date: '2026-11-10'
provider_name: V12
provider_slug: v12
slug: v12-ai-preferences
source_date: '2026-11-10'
source_filename: v12-ai-preferences.yml
source_heading: AI Preferences
source_page: https://v12.sh/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: V12\naid: v12\nurl: https://v12.sh/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: V12 WILL NOT USE RAW, NONPUBLIC CUSTOMER MATERIALS OR RESULTS TO TRAIN ANY AI MODEL, UNLESS CUSTOMER EXPRESSLY\n    AGREES TO THAT USE.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Service uses automated systems, including artificial intelligence, to analyze software and related material\n    for security issues.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Customer may allow software agents,\
  \ developer tools, CI/CD systems, or other applications to use the Service\n    through a token, API, MCP connection, or integration.\nagent_purchases:\n  stance: conditional\n  text: When Customer enables Autopilot, a scheduled review, an API or MCP token, or another automation that can\n    start work, Customer authorizes the Service to consume credits without a separate approval for each run.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://v12.sh/llms.txt\n  x-probed: https://v12.sh\n"
source_yaml_url: https://artifacts.apis.io/v12/ai-preferences/v12-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
- agent_purchases
summary_line: 4 quoted statements, read from V12's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Security
- DevOps
- Automation
- Code Analysis
---
