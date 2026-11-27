---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: design or assist in designing cheats, exploits, automation software, bots, hacks, modes or any other unauthorized third-party software to modify or interfere with the Site or Services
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
    x-probed: https://trainmy.ai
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
name: TrainMyAI
provenance_date: '2026-11-10'
provider_name: TrainMyAI
provider_slug: trainmy
slug: trainmy-ai-preferences
source_date: '2026-11-10'
source_filename: trainmy-ai-preferences.yml
source_heading: AI Preferences
source_page: https://trainmy.ai/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: TrainMyAI\naid: trainmy\nurl: https://trainmy.ai/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: design or assist in designing cheats, exploits, automation software, bots, hacks, modes or any other unauthorized\n    third-party software to modify or interfere with the Site or Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://trainmy.ai\n"
source_yaml_url: https://artifacts.apis.io/trainmy/ai-preferences/trainmy-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from TrainMyAI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Chatbots
- RAG
- Platform
---
