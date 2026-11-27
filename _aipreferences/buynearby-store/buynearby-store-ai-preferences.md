---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: AI chat features are clearly identified as automated
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://buynearby.store/llms.txt
    x-probed: https://buynearby.store
  train_ai:
    stance: prohibited
    text: This data is used only to operate the Services and is handled per our Privacy Policy
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BuyNearby
provenance_date: '2026-11-09'
provider_name: BuyNearby
provider_slug: buynearby-store
slug: buynearby-store-ai-preferences
source_date: '2026-11-09'
source_filename: buynearby-store-ai-preferences.yml
source_heading: AI Preferences
source_page: https://buynearby.store/terms-of-service.php
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BuyNearby\naid: buynearby-store\nurl: https://buynearby.store/terms-of-service.php\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: This data is used only to operate the Services and is handled per our Privacy Policy\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: AI chat features are clearly identified as automated\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n \
  \ llms_txt_url: https://buynearby.store/llms.txt\n  x-probed: https://buynearby.store\n"
source_yaml_url: https://artifacts.apis.io/buynearby-store/ai-preferences/buynearby-store-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
summary_line: 2 quoted statements, read from BuyNearby's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Delivery
- Grocery
- Calgary
- Marketplace
- Local Business
---
