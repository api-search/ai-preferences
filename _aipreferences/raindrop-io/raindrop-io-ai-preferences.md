---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: prohibited
    text: Accounts registered by “bots” or other automated methods are not permitted.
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
    x-probed: https://raindrop.io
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
name: Raindrop.io (bookmarks)
provenance_date: '2026-11-10'
provider_name: Raindrop.io (bookmarks)
provider_slug: raindrop-io
slug: raindrop-io-ai-preferences
source_date: '2026-11-10'
source_filename: raindrop-io-ai-preferences.yml
source_heading: AI Preferences
source_page: https://help.raindrop.io/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Raindrop.io (bookmarks)\naid: raindrop-io\nurl: https://help.raindrop.io/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: prohibited\n  text: Accounts registered by “bots” or other automated methods are not permitted.\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://raindrop.io\n"
source_yaml_url: https://artifacts.apis.io/raindrop-io/ai-preferences/raindrop-io-ai-preferences.yml
stated_fields:
- agent_onboarding
summary_line: 1 quoted statement, read from Raindrop.io (bookmarks)'s own page on 2026-11-10.
synthetic: false
tags:
- Bookmark
- Productivity
- Cloud
- Collaboration
---
