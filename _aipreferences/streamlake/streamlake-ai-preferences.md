---
api_specs:
- filename: streamlake-gateway-api-openapi.yml
  format: yaml
  label: StreamLake Gateway API
  slug: streamlake-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamlake/openapi/streamlake-gateway-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use automated scripts to collect information from or otherwise interact with the Services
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
    x-probed: https://streamlake.ai
  train_ai:
    stance: allowed
    text: create, test, improve, train, or otherwise develop the artificial intelligence or machine learning models, systems, architecture, weights or related technology used by StreamLake in connection with the Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: StreamLake
provenance_date: '2026-11-10'
provider_name: StreamLake
provider_slug: streamlake
slug: streamlake-ai-preferences
source_date: '2026-11-10'
source_filename: streamlake-ai-preferences.yml
source_heading: AI Preferences
source_page: https://streamlake.ai/document/DOC/mgkchnd89grpt1961fw
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: StreamLake\naid: streamlake\nurl: https://streamlake.ai/document/DOC/mgkchnd89grpt1961fw\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: create, test, improve, train, or otherwise develop the artificial intelligence or machine learning models,\n    systems, architecture, weights or related technology used by StreamLake in connection with the Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use automated scripts to collect information from or\
  \ otherwise interact with the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://streamlake.ai\n"
source_yaml_url: https://artifacts.apis.io/streamlake/ai-preferences/streamlake-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from StreamLake's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- LLM
- Model Inference
- Chat Completions
- AI Coding
- Kuaishou
---
