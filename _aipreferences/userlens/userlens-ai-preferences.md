---
api_specs:
- filename: userlens-events-api-openapi.yml
  format: yaml
  label: Userlens Events API
  slug: userlens-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/userlens/openapi/userlens-events-api-openapi.yml
claim_count: 2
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
    stance: allowed
    text: Customer authorizes Userlens to use subprocessors, including infrastructure, communication, analytics, and AI service providers such as Anthropic, to provide the Service.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://userlens.io/llms.txt
    x-probed: https://userlens.io
  train_ai:
    stance: conditional
    text: Userlens may collect, analyze, and use aggregated or de-identified data for product and business development, including improving analytics and AI-powered features, provided it does not identify or reasonably relate to an individual or Customer.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Userlens
provenance_date: '2026-11-10'
provider_name: Userlens
provider_slug: userlens
slug: userlens-ai-preferences
source_date: '2026-11-10'
source_filename: userlens-ai-preferences.yml
source_heading: AI Preferences
source_page: https://userlens.io/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Userlens\naid: userlens\nurl: https://userlens.io/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Userlens may collect, analyze, and use aggregated or de-identified data for product and business development,\n    including improving analytics and AI-powered features, provided it does not identify or reasonably relate to\n    an individual or Customer.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Customer authorizes Userlens to use subprocessors, including infrastructure, communication, analytics, and\n    AI service providers such\
  \ as Anthropic, to provide the Service.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://userlens.io/llms.txt\n  x-probed: https://userlens.io\n"
source_yaml_url: https://artifacts.apis.io/userlens/ai-preferences/userlens-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from Userlens's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Customer Success
- Product Analytics
- AI Agents
- Churn Prediction
- Event Tracking
- B2B SaaS
- Account Intelligence
---
