---
api_specs:
- filename: ticketsdata-openapi-generated.yml
  format: yaml
  label: TicketsData API
  slug: ticketsdata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticketsdata/openapi/_ae-authored/ticketsdata-openapi-generated.yml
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
    stance: prohibited
    text: Automating ticket purchases, bypassing queues, or facilitating resale
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://ticketsdata.com
  train_ai:
    stance: allowed
    text: You may also train machine learning or AI models using Marketplace Data and use those models within your own products and services.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: TicketsData
provenance_date: '2026-11-10'
provider_name: TicketsData
provider_slug: ticketsdata
slug: ticketsdata-ai-preferences
source_date: '2026-11-10'
source_filename: ticketsdata-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ticketsdata.com/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TicketsData\naid: ticketsdata\nurl: https://ticketsdata.com/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: You may also train machine learning or AI models using Marketplace Data and use those models within your\n    own products and services.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: prohibited\n  text: Automating ticket purchases, bypassing queues, or facilitating resale\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://ticketsdata.com\n"
source_yaml_url: https://artifacts.apis.io/ticketsdata/ai-preferences/ticketsdata-ai-preferences.yml
stated_fields:
- train_ai
- agent_purchases
summary_line: 2 quoted statements, read from TicketsData's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Ticketing
- Real-Time Data
- Market Intelligence
---
