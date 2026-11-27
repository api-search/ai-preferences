---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Using bots or automated tools without Drip Shop Live's prior written consent;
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
    content_signals: true
    llms_txt_url: https://www.dripshop.live/llms.txt
    x-probed: https://dripshop.live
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
name: Dripshop
provenance_date: '2026-11-09'
provider_name: Dripshop
provider_slug: dripshop
slug: dripshop-ai-preferences
source_date: '2026-11-09'
source_filename: dripshop-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.dripshop.live/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Dripshop\naid: dripshop\nurl: https://www.dripshop.live/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Using bots or automated tools without Drip Shop Live's prior written consent;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: true\n  ai_txt_url: null\n  llms_txt_url: https://www.dripshop.live/llms.txt\n  x-probed:\
  \ https://dripshop.live\n"
source_yaml_url: https://artifacts.apis.io/dripshop/ai-preferences/dripshop-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Dripshop's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Live Shopping
- Collectibles
- Trading Cards
- Marketplace
- E-Commerce
- Auctions
- Live Streaming
- Payments
- GraphQL
---
