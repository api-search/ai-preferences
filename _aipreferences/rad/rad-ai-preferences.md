---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Using, employing, or operating Bots or other similar forms of automation to engage in any activity or transaction on the Apps;
  agent_onboarding:
    stance: prohibited
    text: Creating user accounts by automated means or under false or fraudulent pretenses;
  agent_purchases:
    stance: prohibited
    text: Using, employing, or operating Bots or other similar forms of automation to engage in any activity or transaction on the Apps;
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://rad.live/llms.txt
    x-probed: https://rad.live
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
name: Rad.
provenance_date: '2026-11-10'
provider_name: Rad.
provider_slug: rad
slug: rad-ai-preferences
source_date: '2026-11-10'
source_filename: rad-ai-preferences.yml
source_heading: AI Preferences
source_page: https://rad.live/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rad.\naid: rad\nurl: https://rad.live/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Creating user accounts by automated means or under false or fraudulent pretenses;\nagent_actions:\n  stance: prohibited\n  text: Using, employing, or operating Bots or other similar forms of automation to engage in any activity or transaction\n    on the Apps;\nagent_purchases:\n  stance: prohibited\n  text: Using, employing, or operating Bots or other\
  \ similar forms of automation to engage in any activity or transaction\n    on the Apps;\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://rad.live/llms.txt\n  x-probed: https://rad.live\n"
source_yaml_url: https://artifacts.apis.io/rad/ai-preferences/rad-ai-preferences.yml
stated_fields:
- agent_onboarding
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from Rad.'s own page on 2026-11-10.
synthetic: false
tags:
- Company
- Video
- Streaming
- Creator Economy
- Artificial Intelligence
- Media
- Monetization
- GraphQL
- MCP
---
