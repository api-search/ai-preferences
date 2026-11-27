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
    x-probed: https://neotaste.com
  train_ai:
    stance: prohibited
    text: Any other use of the App content, in particular for text and data mining in accordance with section 44b of the German Copyright Act (UrhG), is not permitted.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: NeoTaste
provenance_date: '2026-11-10'
provider_name: NeoTaste
provider_slug: neotaste
slug: neotaste-ai-preferences
source_date: '2026-11-10'
source_filename: neotaste-ai-preferences.yml
source_heading: AI Preferences
source_page: https://neotaste.com/de/en/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: NeoTaste\naid: neotaste\nurl: https://neotaste.com/de/en/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Any other use of the App content, in particular for text and data mining in accordance with section 44b\n    of the German Copyright Act (UrhG), is not permitted.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n\
  \  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://neotaste.com\n"
source_yaml_url: https://artifacts.apis.io/neotaste/ai-preferences/neotaste-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from NeoTaste's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Restaurant
- Dining
- Food and Beverage
- Deals
- Discounts
- Consumer App
- Discovery
- Loyalty
- Local
---
