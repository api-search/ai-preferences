---
api_specs:
- filename: harmony-tickets-api-openapi.yml
  format: yaml
  label: Harmony Tickets API
  slug: harmony-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harmony/openapi/harmony-tickets-api-openapi.yml
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use any robot, spider, scraper, or any other automated means to access the Service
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
    llms_txt_url: https://harmony.io/llms.txt
    x-probed: https://www.harmony.io
  train_ai:
    stance: conditional
    text: Company (alone and/or together with its Affiliates and service providers) may generate and commercially exploit Usage Data, as well as use such Usage Data for the purpose of research, development, and further developing Company's products and services (such as improving the Service and training models and algorithms)
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Harmony
provenance_date: '2026-11-09'
provider_name: Harmony
provider_slug: harmony
slug: harmony-ai-preferences
source_date: '2026-11-09'
source_filename: harmony-ai-preferences.yml
source_heading: AI Preferences
source_page: https://harmony.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Harmony\naid: harmony\nurl: https://harmony.io/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: conditional\n  text: Company (alone and/or together with its Affiliates and service providers) may generate and commercially\n    exploit Usage Data, as well as use such Usage Data for the purpose of research, development, and further developing\n    Company's products and services (such as improving the Service and training models and algorithms)\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\n\
  agent_actions:\n  stance: prohibited\n  text: use any robot, spider, scraper, or any other automated means to access the Service\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://harmony.io/llms.txt\n  x-probed: https://www.harmony.io\n"
source_yaml_url: https://artifacts.apis.io/harmony/ai-preferences/harmony-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Harmony's own page on 2026-11-09.
synthetic: false
tags:
- ITSM
- Service Desk
- Ticketing
- Enterprise Service Management
- AI Agents
- IT Automation
- Help Desk
- Identity
- Company
---
