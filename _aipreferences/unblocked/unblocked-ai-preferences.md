---
api_specs:
- filename: unblocked-answers-api-openapi.yml
  format: yaml
  label: Unblocked Answers API
  slug: unblocked-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unblocked/openapi/unblocked-answers-api-openapi.yml
- filename: unblocked-collections-api-openapi.yml
  format: yaml
  label: Unblocked Collections API
  slug: unblocked-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unblocked/openapi/unblocked-collections-api-openapi.yml
- filename: unblocked-documents-api-openapi.yml
  format: yaml
  label: Unblocked Documents API
  slug: unblocked-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unblocked/openapi/unblocked-documents-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use or launch any automated system, including without limitation any “robot” or “spider” that accesses the Service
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
    llms_txt_url: https://getunblocked.com/llms.txt
    x-probed: https://getunblocked.com
  train_ai:
    stance: prohibited
    text: Unblocked will only use Customer Data to provide the Service under this Agreement.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Unblocked
provenance_date: '2026-11-10'
provider_name: Unblocked
provider_slug: unblocked
slug: unblocked-ai-preferences
source_date: '2026-11-10'
source_filename: unblocked-ai-preferences.yml
source_heading: AI Preferences
source_page: https://getunblocked.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Unblocked\naid: unblocked\nurl: https://getunblocked.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Unblocked will only use Customer Data to provide the Service under this Agreement.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use or launch any automated system, including without limitation any “robot” or “spider” that accesses the\n    Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://getunblocked.com/llms.txt\n  x-probed: https://getunblocked.com\n"
source_yaml_url: https://artifacts.apis.io/unblocked/ai-preferences/unblocked-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Unblocked's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Developer Tools
- Artificial Intelligence
- Developer Experience
- Knowledge Management
- Code Review
- MCP
- AI Agents
- Context Engineering
- Search
---
