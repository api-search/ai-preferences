---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may not use automated systems (e.g., robots, spiders, etc.) to access the Sites, except through services EatStreet provides or authorizes for that purpose, such as EatStreet's services for AI assistants.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: If you use the Services through a third-party AI assistant, such as ChatGPT, Claude and Gemini, the assistant presents information EatStreet provides about Merchants, menus, prices, fees and timing, and may summarize or reword it.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://eatstreet.com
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
name: EatStreet
provenance_date: '2026-11-09'
provider_name: EatStreet
provider_slug: eatstreet
slug: eatstreet-ai-preferences
source_date: '2026-11-09'
source_filename: eatstreet-ai-preferences.yml
source_heading: AI Preferences
source_page: https://eatstreet.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: EatStreet\naid: eatstreet\nurl: https://eatstreet.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: If you use the Services through a third-party AI assistant, such as ChatGPT, Claude and Gemini, the assistant\n    presents information EatStreet provides about Merchants, menus, prices, fees and timing, and may summarize or\n    reword it.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You may not use automated systems (e.g., robots, spiders,\
  \ etc.) to access the Sites, except through services\n    EatStreet provides or authorizes for that purpose, such as EatStreet's services for AI assistants.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://eatstreet.com\n"
source_yaml_url: https://artifacts.apis.io/eatstreet/ai-preferences/eatstreet-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from EatStreet's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Food Delivery
- Restaurant
- Online Ordering
- Marketplace
- Local Commerce
- Consumer
- Point-of-Sale
- OAuth
- Authentication
---
