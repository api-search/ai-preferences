---
api_specs:
- filename: nrouter-openapi-generated.yml
  format: yaml
  label: CloudAct API
  slug: nrouter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nrouter/openapi/_ae-authored/nrouter-openapi-generated.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use the Service to develop a competing product by scraping models, pricing, or architecture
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
    llms_txt_url: https://nrouter.ai/llms.txt
    x-probed: https://nrouter.ai
  train_ai:
    stance: prohibited
    text: CloudAct Inc. does not claim ownership of your content and does not use it to train models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: CloudAct
provenance_date: '2026-11-10'
provider_name: CloudAct
provider_slug: nrouter
slug: nrouter-ai-preferences
source_date: '2026-11-10'
source_filename: nrouter-ai-preferences.yml
source_heading: AI Preferences
source_page: https://nrouter.ai/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: CloudAct\naid: nrouter\nurl: https://nrouter.ai/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: CloudAct Inc. does not claim ownership of your content and does not use it to train models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use the Service to develop a competing product by scraping models, pricing, or architecture\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n \
  \ ai_txt_url: null\n  llms_txt_url: https://nrouter.ai/llms.txt\n  x-probed: https://nrouter.ai\n"
source_yaml_url: https://artifacts.apis.io/nrouter/ai-preferences/nrouter-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from CloudAct's own page on 2026-11-10.
synthetic: false
tags:
- Company
- LLM Gateway
- AI Infrastructure
- Smart Routing
- Token Management
---
