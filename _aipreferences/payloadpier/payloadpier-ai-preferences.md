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
    text: A daily wallet cap limits prepaid spending; included subscription units are controlled by plan quota independently.
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://payloadpier.com/llms.txt
    x-probed: https://payloadpier.com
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
name: PayloadPier
provenance_date: '2026-11-10'
provider_name: PayloadPier
provider_slug: payloadpier
slug: payloadpier-ai-preferences
source_date: '2026-11-10'
source_filename: payloadpier-ai-preferences.yml
source_heading: AI Preferences
source_page: https://payloadpier.com/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: PayloadPier\naid: payloadpier\nurl: https://payloadpier.com/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: conditional\n  text: A daily wallet cap limits prepaid spending; included subscription units are controlled by plan quota independently.\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://payloadpier.com/llms.txt\n\
  \  x-probed: https://payloadpier.com\n"
source_yaml_url: https://artifacts.apis.io/payloadpier/ai-preferences/payloadpier-ai-preferences.yml
stated_fields:
- agent_purchases
summary_line: 1 quoted statement, read from PayloadPier's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Pricing
- Supplier Comparison
- Data Processing
---
