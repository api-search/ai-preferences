---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (2) navigate or search the Hungryroot Platform with any tool, software, agent, engine or other means (including bots, avatars, intelligent agents, or spiders)
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Services may include AI-powered chatbots and other artificial intelligence features (collectively, "AI Features").
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.hungryroot.com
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
name: Hungryroot
provenance_date: '2026-11-09'
provider_name: Hungryroot
provider_slug: hungryroot
slug: hungryroot-ai-preferences
source_date: '2026-11-09'
source_filename: hungryroot-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.hungryroot.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Hungryroot\naid: hungryroot\nurl: https://www.hungryroot.com/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Services may include AI-powered chatbots and other artificial intelligence features (collectively, \"AI\n    Features\").\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (2) navigate or search the Hungryroot Platform with any tool, software, agent, engine or other means (including\n    bots, avatars, intelligent\
  \ agents, or spiders)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.hungryroot.com\n"
source_yaml_url: https://artifacts.apis.io/hungryroot/ai-preferences/hungryroot-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Hungryroot's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Grocery
- Meal Kit
- Food Delivery
- Direct to Consumer
- Personalization
- E-Commerce
- Consumer
---
