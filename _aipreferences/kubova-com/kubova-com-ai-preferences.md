---
api_specs:
- filename: kubova-com-openapi-generated.yml
  format: yaml
  label: kubova-com API
  slug: kubova-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kubova-com/openapi/_ae-authored/kubova-com-openapi-generated.yml
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: query the Service by automated or systematic means to derive, replicate, or benchmark its methods
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The same functionality is available through our REST API and our MCP server for use inside AI assistants and agents.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://kubova.com/llms.txt
    x-probed: https://kubova.com
  train_ai:
    stance: prohibited
    text: to build datasets or train models from its results
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: kubova-com
provenance_date: '2026-11-09'
provider_name: kubova-com
provider_slug: kubova-com
slug: kubova-com-ai-preferences
source_date: '2026-11-09'
source_filename: kubova-com-ai-preferences.yml
source_heading: AI Preferences
source_page: https://kubova.com/en/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: kubova-com\naid: kubova-com\nurl: https://kubova.com/en/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: to build datasets or train models from its results\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The same functionality is available through our REST API and our MCP server for use inside AI assistants\n    and agents.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: query the Service by automated or systematic means to derive, replicate, or benchmark its methods\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://kubova.com/llms.txt\n  x-probed: https://kubova.com\n"
source_yaml_url: https://artifacts.apis.io/kubova-com/ai-preferences/kubova-com-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from kubova-com's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Logistics
- 3D-Loading
- Container-Optimization
---
