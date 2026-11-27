---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You agree not to use, or cause to be used, any manual or automated program, tool, or process, (including any scraper or spider robot), to extract, scrape, data mine, transmit, or publish, any part of the Offr Portal.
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
    llms_txt_url: https://offr.io/llms.txt
    x-probed: https://offr.io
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
name: Offr
provenance_date: '2026-11-10'
provider_name: Offr
provider_slug: offr
slug: offr-ai-preferences
source_date: '2026-11-10'
source_filename: offr-ai-preferences.yml
source_heading: AI Preferences
source_page: https://offr.io/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Offr\naid: offr\nurl: https://offr.io/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You agree not to use, or cause to be used, any manual or automated program, tool, or process, (including\n    any scraper or spider robot), to extract, scrape, data mine, transmit, or publish, any part of the Offr Portal.\nagent_purchases:\n  stance: unstated\n  text: null\n\
  signals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://offr.io/llms.txt\n  x-probed: https://offr.io\n"
source_yaml_url: https://artifacts.apis.io/offr/ai-preferences/offr-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Offr's own page on 2026-11-10.
synthetic: false
tags:
- Company
- PropTech
- Real Estate
- Property Transactions
- Auctions
- Lettings
- Offer Management
- Ireland
---
