---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: whether manually or with the use of any robot, spider, crawler, search or retrieval application, or other manual or automatic device, process or method, to access the Services and retrieve, index and/or data-mine information
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: The Platform may allow you to connect or integrate your Account with third-party artificial intelligence or large language model services or accounts
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.boards.com/llms.txt
    x-probed: https://www.boards.com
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
name: Boards
provenance_date: '2026-11-09'
provider_name: Boards
provider_slug: boards
slug: boards-ai-preferences
source_date: '2026-11-09'
source_filename: boards-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.boards.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Boards\naid: boards\nurl: https://www.boards.com/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: The Platform may allow you to connect or integrate your Account with third-party artificial intelligence\n    or large language model services or accounts\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: whether manually or with the use of any robot, spider, crawler, search or retrieval application, or other\n    manual or automatic\
  \ device, process or method, to access the Services and retrieve, index and/or data-mine information\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.boards.com/llms.txt\n  x-probed: https://www.boards.com\n"
source_yaml_url: https://artifacts.apis.io/boards/ai-preferences/boards-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Boards's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Consumer
- Network Marketing
- Direct Sales
- Collaboration
- Team Enablement
- Mobile App
- Software-as-a-Service
---
