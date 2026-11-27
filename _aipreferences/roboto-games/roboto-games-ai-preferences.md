---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: (f) without our written permission, scrape or bulk collect content from the Services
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
    x-probed: https://www.robotogames.com
  train_ai:
    stance: conditional
    text: (f) without our written permission, scrape or bulk collect content from the Services, or use the Services or their content to train, develop, or evaluate AI or machine-learning models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Roboto Games
provenance_date: '2026-11-10'
provider_name: Roboto Games
provider_slug: roboto-games
slug: roboto-games-ai-preferences
source_date: '2026-11-10'
source_filename: roboto-games-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.robotogames.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Roboto Games\naid: roboto-games\nurl: https://www.robotogames.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: (f) without our written permission, scrape or bulk collect content from the Services, or use the Services\n    or their content to train, develop, or evaluate AI or machine-learning models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: (f) without our written permission, scrape or bulk collect content from the Services\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.robotogames.com\n"
source_yaml_url: https://artifacts.apis.io/roboto-games/ai-preferences/roboto-games-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Roboto Games's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Video Games
- Game Development
- Game Studio
- Survival Crafting
- Entertainment
- Consumer
---
