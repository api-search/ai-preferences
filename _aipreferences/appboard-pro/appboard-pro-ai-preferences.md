---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Using automated tools, bots, or scripts to cast votes or manipulate rankings.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: if you use the optional prefill feature, we retrieve your submitted URL and send its public page content to a third-party AI provider to draft your listing.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://appboard.pro/llms.txt
    x-probed: https://appboard.pro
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
name: AppBoard
provenance_date: '2026-11-09'
provider_name: AppBoard
provider_slug: appboard-pro
slug: appboard-pro-ai-preferences
source_date: '2026-11-09'
source_filename: appboard-pro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://appboard.pro/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: AppBoard\naid: appboard-pro\nurl: https://appboard.pro/terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: if you use the optional prefill feature, we retrieve your submitted URL and send its public page content\n    to a third-party AI provider to draft your listing.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Using automated tools, bots, or scripts to cast votes or manipulate rankings.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://appboard.pro/llms.txt\n  x-probed: https://appboard.pro\n"
source_yaml_url: https://artifacts.apis.io/appboard-pro/ai-preferences/appboard-pro-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from AppBoard's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Product Discovery
- Free
- Community
---
