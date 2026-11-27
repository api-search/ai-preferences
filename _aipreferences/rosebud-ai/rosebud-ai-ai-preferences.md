---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: use spiders, crawlers, robots, scrapers, automated tools, or any other similar means to access the Services
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: ROSEBUD USES OPENAI’S GPT AND REPLICATE, INC.’S APPLICATION PROGRAMMING INTERFACES
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://rosebud.ai/llms.txt
    x-probed: https://rosebud.ai
  train_ai:
    stance: allowed
    text: for any purpose, including training
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Rosebud AI
provenance_date: '2026-11-10'
provider_name: Rosebud AI
provider_slug: rosebud-ai
slug: rosebud-ai-ai-preferences
source_date: '2026-11-10'
source_filename: rosebud-ai-ai-preferences.yml
source_heading: AI Preferences
source_page: https://rosebud.ai/terms-of-service
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rosebud AI\naid: rosebud-ai\nurl: https://rosebud.ai/terms-of-service\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: allowed\n  text: for any purpose, including training\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: ROSEBUD USES OPENAI’S GPT AND REPLICATE, INC.’S APPLICATION PROGRAMMING INTERFACES\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: use spiders, crawlers, robots, scrapers, automated tools, or any other similar means to access the Services\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n \
  \ aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://rosebud.ai/llms.txt\n  x-probed: https://rosebud.ai\n"
source_yaml_url: https://artifacts.apis.io/rosebud-ai/ai-preferences/rosebud-ai-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Rosebud AI's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Game Development
- Game Creation
- No-Code
- Vibe Coding
- Generative AI
- Multiplayer
- Consumer
---
