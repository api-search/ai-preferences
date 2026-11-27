---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: “crawl”, “scrape”, or “spider” the Services or any portion of the Services (including any and all data contained therein) (through use of manual or automated means)
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by “bots” or other automated methods are not permitted under any circumstances.
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: null
    content_signals: null
    llms_txt_url: https://muckrack.com/llms.txt
    x-probed: https://muckrack.com
  train_ai:
    stance: prohibited
    text: You must not use the Services or Content for the development of any software program, including, but not limited to, training a machine learning or artificial intelligence (AI) system.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Muck Rack
provenance_date: '2026-11-10'
provider_name: Muck Rack
provider_slug: muck-rack
slug: muck-rack-ai-preferences
source_date: '2026-11-10'
source_filename: muck-rack-ai-preferences.yml
source_heading: AI Preferences
source_page: https://muckrack.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Muck Rack\naid: muck-rack\nurl: https://muckrack.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You must not use the Services or Content for the development of any software program, including, but not\n    limited to, training a machine learning or artificial intelligence (AI) system.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by “bots” or other automated methods are not permitted under any circumstances.\nagent_actions:\n  stance: prohibited\n  text: “crawl”,\
  \ “scrape”, or “spider” the Services or any portion of the Services (including any and all data contained\n    therein) (through use of manual or automated means)\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: null\n  content_signals: null\n  ai_txt_url: null\n  llms_txt_url: https://muckrack.com/llms.txt\n  x-probed: https://muckrack.com\n"
source_yaml_url: https://artifacts.apis.io/muck-rack/ai-preferences/muck-rack-ai-preferences.yml
stated_fields:
- train_ai
- agent_onboarding
- agent_actions
summary_line: 3 quoted statements, read from Muck Rack's own page on 2026-11-10.
synthetic: false
tags:
- Public Relations
- Media Monitoring
- Media Database
- Journalists
- Communications
- Press Releases
- Earned Media
- Social Listening
- Marketing
- News
- Analytics
- Company
---
