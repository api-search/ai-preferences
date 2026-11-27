---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using any data mining, robots, or similar data gathering and extraction tools.
  agent_onboarding:
    stance: prohibited
    text: creating user accounts by automated means or under false pretenses.
  agent_purchases:
    stance: prohibited
    text: Use a buying agent or purchasing agent to make purchases on the Services.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://www.mothergames.com
  train_ai:
    stance: unstated
    text: AI interactions may be recorded and used to improve our Services, ensuring compliance with our Privacy Policy.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Mother Games
provenance_date: '2026-11-10'
provider_name: Mother Games
provider_slug: mother-games
slug: mother-games-ai-preferences
source_date: '2026-11-10'
source_filename: mother-games-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.mothergames.com/policy/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Mother Games\naid: mother-games\nurl: https://www.mothergames.com/policy/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: AI interactions may be recorded and used to improve our Services, ensuring compliance with our Privacy Policy.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: creating user accounts by automated means or under false pretenses.\nagent_actions:\n  stance: prohibited\n  text: Engage in any automated use of the system, such as using scripts to send comments or messages, or using\n\
  \    any data mining, robots, or similar data gathering and extraction tools.\nagent_purchases:\n  stance: prohibited\n  text: Use a buying agent or purchasing agent to make purchases on the Services.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.mothergames.com\n"
source_yaml_url: https://artifacts.apis.io/mother-games/ai-preferences/mother-games-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Mother Games's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Gaming
- Mobile Games
- Social Games
- Entertainment
---
