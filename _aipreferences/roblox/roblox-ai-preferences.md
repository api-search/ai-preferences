---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: access the Services using any means (for example, through data mining, robots, crawlers, scrapers or other automated data gathering and extraction tools) in connection with the training, development, or use of machine learning models or AI;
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
    x-probed: https://www.roblox.com
  train_ai:
    stance: allowed
    text: in connection with developing, improving, or training any AI or machine learning models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Roblox
provenance_date: '2026-11-10'
provider_name: Roblox
provider_slug: roblox
slug: roblox-ai-preferences
source_date: '2026-11-10'
source_filename: roblox-ai-preferences.yml
source_heading: AI Preferences
source_page: https://en.help.roblox.com/hc/en-us/articles/115004647846-Roblox-Terms-of-Use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Roblox\naid: roblox\nurl: https://en.help.roblox.com/hc/en-us/articles/115004647846-Roblox-Terms-of-Use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: allowed\n  text: in connection with developing, improving, or training any AI or machine learning models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: access the Services using any means (for example, through data mining, robots, crawlers, scrapers or other\n    automated data gathering and extraction\
  \ tools) in connection with the training, development, or use of machine\n    learning models or AI;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.roblox.com\n"
source_yaml_url: https://artifacts.apis.io/roblox/ai-preferences/roblox-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Roblox's own page on 2026-11-10.
synthetic: false
tags:
- Assets
- Datastores
- Game Development
- Games
- Luau
- Messaging
- Open Cloud
- Roblox
- Scripting
- Studio
- UGC
- Universes
- Video Games
- Gaming
---
