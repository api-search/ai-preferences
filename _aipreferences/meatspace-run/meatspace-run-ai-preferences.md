---
api_specs:
- filename: meatspace-run-keys-api-openapi.yml
  format: yaml
  label: meatspace-run Keys API
  slug: meatspace-run-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meatspace-run/openapi/meatspace-run-keys-api-openapi.yml
- filename: meatspace-run-mcp-api-openapi.yml
  format: yaml
  label: meatspace-run MCP API
  slug: meatspace-run-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meatspace-run/openapi/meatspace-run-mcp-api-openapi.yml
- filename: meatspace-run-requests-api-openapi.yml
  format: yaml
  label: meatspace-run Requests API
  slug: meatspace-run-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meatspace-run/openapi/meatspace-run-requests-api-openapi.yml
- filename: meatspace-run-review-api-openapi.yml
  format: yaml
  label: meatspace-run Review API
  slug: meatspace-run-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meatspace-run/openapi/meatspace-run-review-api-openapi.yml
- filename: meatspace-run-status-api-openapi.yml
  format: yaml
  label: meatspace-run Status API
  slug: meatspace-run-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meatspace-run/openapi/meatspace-run-status-api-openapi.yml
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: allowed
    text: enables AI agents to submit decision requests for human review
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
    llms_txt_url: https://meatspace.run/llms.txt
    x-probed: https://meatspace.run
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
name: meatspace-run
provenance_date: '2026-11-10'
provider_name: meatspace-run
provider_slug: meatspace-run
slug: meatspace-run-ai-preferences
source_date: '2026-11-10'
source_filename: meatspace-run-ai-preferences.yml
source_heading: AI Preferences
source_page: https://meatspace.run/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: meatspace-run\naid: meatspace-run\nurl: https://meatspace.run/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: enables AI agents to submit decision requests for human review\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://meatspace.run/llms.txt\n  x-probed: https://meatspace.run\n"
source_yaml_url: https://artifacts.apis.io/meatspace-run/ai-preferences/meatspace-run-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from meatspace-run's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Human-in-the-Loop
- Automation
---
