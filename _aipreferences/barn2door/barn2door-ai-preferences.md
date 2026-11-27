---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: This includes use of any webcrawlers, spiders, bots or third-party generative artificial intelligence (AI) solutions that incorporate any of Barn2Door’s content.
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
    x-probed: https://www.barn2door.com
  train_ai:
    stance: unstated
    text: null
  train_genai:
    stance: prohibited
    text: This includes use of any webcrawlers, spiders, bots or third-party generative artificial intelligence (AI) solutions that incorporate any of Barn2Door’s content.
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Barn2Door
provenance_date: '2026-11-09'
provider_name: Barn2Door
provider_slug: barn2door
slug: barn2door-ai-preferences
source_date: '2026-11-09'
source_filename: barn2door-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.barn2door.com/legal#terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Barn2Door\naid: barn2door\nurl: https://www.barn2door.com/legal#terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: prohibited\n  text: This includes use of any webcrawlers, spiders, bots or third-party generative artificial intelligence (AI)\n    solutions that incorporate any of Barn2Door’s content.\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: This includes use of any webcrawlers, spiders, bots or third-party generative artificial intelligence\
  \ (AI)\n    solutions that incorporate any of Barn2Door’s content.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.barn2door.com\n"
source_yaml_url: https://artifacts.apis.io/barn2door/ai-preferences/barn2door-ai-preferences.yml
stated_fields:
- train_genai
- agent_actions
summary_line: 2 quoted statements, read from Barn2Door's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Agriculture
- Food
- E-Commerce
- Farm Management
- Local Food
- Payments
- Logistics
- Software-as-a-Service
---
