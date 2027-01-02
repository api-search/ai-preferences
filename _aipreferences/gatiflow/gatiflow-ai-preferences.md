---
api_specs:
- filename: gatiflow-public-api-openapi.yml
  format: yaml
  label: GatiFlow Public API
  slug: gatiflow-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatiflow/openapi/gatiflow-public-api-openapi.yml
- filename: gatiflow-usage-api-openapi.yml
  format: yaml
  label: GatiFlow Usage API
  slug: gatiflow-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatiflow/openapi/gatiflow-usage-api-openapi.yml
- filename: gatiflow-webhooks-api-openapi.yml
  format: yaml
  label: GatiFlow Webhooks API
  slug: gatiflow-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatiflow/openapi/gatiflow-webhooks-api-openapi.yml
- filename: gatiflow-agent-api-openapi.yml
  format: yaml
  label: GatiFlow Agent API
  slug: gatiflow-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatiflow/openapi/gatiflow-agent-api-openapi.yml
- filename: gatiflow-intelligence-api-openapi.yml
  format: yaml
  label: GatiFlow Intelligence API
  slug: gatiflow-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gatiflow/openapi/gatiflow-intelligence-api-openapi.yml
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
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://gatiflow.io/llms.txt
    x-probed: https://gatiflow.io
  train_ai:
    stance: prohibited
    text: GatiFlow does not sell Customer Data, and does not use Customer Data to train shared machine-learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: GatiFlow
provenance_date: '2026-11-09'
provider_name: GatiFlow
provider_slug: gatiflow
slug: gatiflow-ai-preferences
source_date: '2026-11-09'
source_filename: gatiflow-ai-preferences.yml
source_heading: AI Preferences
source_page: https://gatiflow.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: GatiFlow\naid: gatiflow\nurl: https://gatiflow.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: GatiFlow does not sell Customer Data, and does not use Customer Data to train shared machine-learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://gatiflow.io/llms.txt\n  x-probed:\
  \ https://gatiflow.io\n"
source_yaml_url: https://artifacts.apis.io/gatiflow/ai-preferences/gatiflow-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from GatiFlow's own page on 2026-11-09.
synthetic: false
tags:
- Market Intelligence
- Developer Signals
- Trends
- Hiring
- Open Source
- Research
- B2B SaaS
- Artificial Intelligence
- x402
- Agentic Commerce
---
