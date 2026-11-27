---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: unstated
    text: null
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: conditional
    text: Agents may use the sponsorship API with an authorized external wallet when the selected payment method is enabled.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://bestbid.lol/llms.txt
    x-probed: https://bestbid.lol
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
name: BestBid.lol
provenance_date: '2026-11-09'
provider_name: BestBid.lol
provider_slug: bestbid-lol
slug: bestbid-lol-ai-preferences
source_date: '2026-11-09'
source_filename: bestbid-lol-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bestbid.lol/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BestBid.lol\naid: bestbid-lol\nurl: https://bestbid.lol/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: conditional\n  text: Agents may use the sponsorship API with an authorized external wallet when the selected payment method is\n    enabled.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://bestbid.lol/llms.txt\n\
  \  x-probed: https://bestbid.lol\n"
source_yaml_url: https://artifacts.apis.io/bestbid-lol/ai-preferences/bestbid-lol-ai-preferences.yml
stated_fields:
- agent_purchases
summary_line: 1 quoted statement, read from BestBid.lol's own page on 2026-11-09.
synthetic: false
tags:
- Advertising
- Marketplace
- Rankings
- Transparency
- Community
---
