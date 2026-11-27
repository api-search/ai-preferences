---
api_specs:
- filename: inferindex-dev-mcp.json
  format: json
  label: InferIndex API
  slug: inferindex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inferindex-dev/openapi/inferindex-dev-mcp.json
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Requests are rate-limited, per IP address or per API key; over the limit, you'll get HTTP 429 . Current limits are listed in the API documentation .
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
    llms_txt_url: https://inferindex.dev/llms.txt
    x-probed: https://inferindex.dev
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
name: inferindex-dev
provenance_date: '2026-11-09'
provider_name: inferindex-dev
provider_slug: inferindex-dev
slug: inferindex-dev-ai-preferences
source_date: '2026-11-09'
source_filename: inferindex-dev-ai-preferences.yml
source_heading: AI Preferences
source_page: https://inferindex.dev/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: inferindex-dev\naid: inferindex-dev\nurl: https://inferindex.dev/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Requests are rate-limited, per IP address or per API key; over the limit, you'll get HTTP 429 . Current\n    limits are listed in the API documentation .\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url:\
  \ null\n  llms_txt_url: https://inferindex.dev/llms.txt\n  x-probed: https://inferindex.dev\n"
source_yaml_url: https://artifacts.apis.io/inferindex-dev/ai-preferences/inferindex-dev-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from inferindex-dev's own page on 2026-11-09.
synthetic: false
tags:
- LLM
- Pricing
- Index
- Data
---
