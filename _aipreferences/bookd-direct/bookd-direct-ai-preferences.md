---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Give true details, only book stays you intend to take, and don't misuse the site or the AI connector.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: On bookd.direct and through AI assistants such as ChatGPT and Claude you can send booking requests to independent B&Bs, guesthouses and small hotels
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://bookd.direct/llms.txt
    x-probed: https://bookd.direct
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
name: Bookd
provenance_date: '2026-11-09'
provider_name: Bookd
provider_slug: bookd-direct
slug: bookd-direct-ai-preferences
source_date: '2026-11-09'
source_filename: bookd-direct-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bookd.direct/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Bookd\naid: bookd-direct\nurl: https://bookd.direct/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: On bookd.direct and through AI assistants such as ChatGPT and Claude you can send booking requests to independent\n    B&Bs, guesthouses and small hotels\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Give true details, only book stays you intend to take, and don't misuse the site or the AI connector.\nagent_purchases:\n  stance: unstated\n \
  \ text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bookd.direct/llms.txt\n  x-probed: https://bookd.direct\n"
source_yaml_url: https://artifacts.apis.io/bookd-direct/ai-preferences/bookd-direct-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Bookd's own page on 2026-11-09.
synthetic: false
tags:
- Booking
- Direct Booking
- Independent Hotels
- B&B
- Rentals
- Property Owners
---
