---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You must not use automated tools to copy or monitor BOOKMAX.NET pages or Service content where this would interfere with the Service or violate applicable law or the rights of BOOKMAX.NET.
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
    llms_txt_url: https://www.bookmax.net/llms.txt
    x-probed: https://bookmax.net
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
name: Bookmax
provenance_date: '2026-11-09'
provider_name: Bookmax
provider_slug: bookmax-net
slug: bookmax-net-ai-preferences
source_date: '2026-11-09'
source_filename: bookmax-net-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.bookmax.net/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bookmax\naid: bookmax-net\nurl: https://www.bookmax.net/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: You must not use automated tools to copy or monitor BOOKMAX.NET pages or Service content where this would\n    interfere with the Service or violate applicable law or the rights of BOOKMAX.NET.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals:\
  \ false\n  ai_txt_url: null\n  llms_txt_url: https://www.bookmax.net/llms.txt\n  x-probed: https://bookmax.net\n"
source_yaml_url: https://artifacts.apis.io/bookmax-net/ai-preferences/bookmax-net-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Bookmax's own page on 2026-11-09.
synthetic: false
tags:
- Bookmark
- Online Service
- Austria
- Free
- Premium
---
