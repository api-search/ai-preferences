---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use automated systems (bots, scrapers) to access the Service
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: Photos you use with AI features are processed by third-party AI providers, as described in our Privacy Policy
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://chewable.app/llms.txt
    x-probed: https://chewable.app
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
name: Chewable
provenance_date: '2026-11-09'
provider_name: Chewable
provider_slug: chewable-fit
slug: chewable-fit-ai-preferences
source_date: '2026-11-09'
source_filename: chewable-fit-ai-preferences.yml
source_heading: AI Preferences
source_page: https://thraed.chewable.app/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Chewable\naid: chewable-fit\nurl: https://thraed.chewable.app/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  sources:\n  - https://foodie.chewable.app/terms\n  - https://thraed.chewable.app/terms\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: Photos you use with AI features are processed by third-party AI providers, as described in our Privacy Policy\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use automated systems (bots, scrapers) to access the Service\nagent_purchases:\n  stance:\
  \ unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://chewable.app/llms.txt\n  x-probed: https://chewable.app\n"
source_yaml_url: https://artifacts.apis.io/chewable-fit/ai-preferences/chewable-fit-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Chewable's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Mobile App
- iOS
- Recipes
- Meal Planning
- Fitness
- Strength Training
- Fashion
- Virtual Try-On
- Artificial Intelligence
- MCP
---
