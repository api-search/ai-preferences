---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: You are a human individual or an individual acting on behalf of a business entity, and not a machine (machine-generated Accounts are not allowed).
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
    llms_txt_url: null
    x-probed: https://www.cargobase.com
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
name: Cargobase
provenance_date: '2026-11-09'
provider_name: Cargobase
provider_slug: cargobase
slug: cargobase-ai-preferences
source_date: '2026-11-09'
source_filename: cargobase-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.cargobase.com/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Cargobase\naid: cargobase\nurl: https://www.cargobase.com/terms-and-conditions\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: You are a human individual or an individual acting on behalf of a business entity, and not a machine (machine-generated\n    Accounts are not allowed).\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://www.cargobase.com\n"
source_yaml_url: https://artifacts.apis.io/cargobase/ai-preferences/cargobase-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from Cargobase's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Logistics
- Transportation Management System
- Freight
- Supply Chain
- Spot Freight
- Freight Procurement
- Shipping
---
