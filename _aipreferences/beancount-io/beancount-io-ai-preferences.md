---
api_specs:
- filename: beancount-io-ledger-api-openapi.yml
  format: yaml
  label: Beancount.io Ledger API
  slug: beancount-io-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beancount-io/openapi/beancount-io-ledger-api-openapi.yml
- filename: beancount-io-mcp-api-openapi.yml
  format: yaml
  label: Beancount.io MCP API
  slug: beancount-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beancount-io/openapi/beancount-io-mcp-api-openapi.yml
- filename: beancount-io-graph-ql-api-openapi.yml
  format: yaml
  label: Beancount.io Graph QL API
  slug: beancount-io-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/beancount-io/openapi/beancount-io-graph-ql-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to scrape or otherwise use automated means to access or gather information from the Service, and agree not to bypass any robot exclusion measures we may put into place.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: 'The Service includes optional artificial intelligence features powered by Claude API from Anthropic Inc., including: AI Chat Assistant for conversational help with your accounting data'
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://beancount.io/llms.txt
    x-probed: https://beancount.io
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
name: Beancount.io
provenance_date: '2026-11-09'
provider_name: Beancount.io
provider_slug: beancount-io
slug: beancount-io-ai-preferences
source_date: '2026-11-09'
source_filename: beancount-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://beancount.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Beancount.io\naid: beancount-io\nurl: https://beancount.io/terms-of-service\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: 'The Service includes optional artificial intelligence features powered by Claude API from Anthropic Inc.,\n    including: AI Chat Assistant for conversational help with your accounting data'\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to scrape or otherwise use automated means to access or gather information\
  \ from the Service,\n    and agree not to bypass any robot exclusion measures we may put into place.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://beancount.io/llms.txt\n  x-probed: https://beancount.io\n"
source_yaml_url: https://artifacts.apis.io/beancount-io/ai-preferences/beancount-io-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Beancount.io's own page on 2026-11-09.
synthetic: false
tags:
- Accounting
- Finance
- Software-as-a-Service
- Open Source
- Collaboration
---
