---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: (g) attempt to break any security or verification measure
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: to process them, including with automated tools and artificial intelligence, in order to show you your posts and to suggest and draft spots for your guides
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://rexby.com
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
name: Rexby
provenance_date: '2026-11-10'
provider_name: Rexby
provider_slug: rexby
slug: rexby-ai-preferences
source_date: '2026-11-10'
source_filename: rexby-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.rexby.com/termsofuse
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Rexby\naid: rexby\nurl: https://www.rexby.com/termsofuse\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: to process them, including with automated tools and artificial intelligence, in order to show you your posts\n    and to suggest and draft spots for your guides\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: (g) attempt to break any security or verification measure\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://rexby.com\n"
source_yaml_url: https://artifacts.apis.io/rexby/ai-preferences/rexby-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Rexby's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Travel
- Travel Guides
- Maps
- Trip Planning
- Creator Economy
- Consumer App
- Mobile
---
