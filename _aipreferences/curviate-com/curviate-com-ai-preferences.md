---
api_specs:
- filename: curviate-com-openapi.json
  format: json
  label: Curviate API
  slug: curviate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/curviate-com/openapi/curviate-com-openapi.json
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: allowed
    text: Curviate is built to be used by AI agents and automated clients as much as by people directly. When you issue an API key or authorize an OAuth connector, for example to connect an AI agent like Claude, or your own code, to your workspace, that agent or application can take any action within the access you granted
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
    llms_txt_url: https://curviate.com/llms.txt
    x-probed: https://curviate.com
  train_ai:
    stance: prohibited
    text: Train a model on data obtained through the Service, or use the Service to build a directly competing product.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: curviate-com
provenance_date: '2026-11-09'
provider_name: curviate-com
provider_slug: curviate-com
slug: curviate-com-ai-preferences
source_date: '2026-11-09'
source_filename: curviate-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://curviate.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: curviate-com\naid: curviate-com\nurl: https://curviate.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Train a model on data obtained through the Service, or use the Service to build a directly competing product.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: allowed\n  text: Curviate is built to be used by AI agents and automated clients as much as by people directly. When you\n    issue an API key or authorize an OAuth connector, for example to connect\
  \ an AI agent like Claude, or your own\n    code, to your workspace, that agent or application can take any action within the access you granted\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://curviate.com/llms.txt\n  x-probed: https://curviate.com\n"
source_yaml_url: https://artifacts.apis.io/curviate-com/ai-preferences/curviate-com-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from curviate-com's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- LinkedIn
- Automation
- Agents
---
