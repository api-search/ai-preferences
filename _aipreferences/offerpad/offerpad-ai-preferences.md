---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: spidering, screen scraping, database scraping, or any other activity intended to obtain lists of users or other information
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: prohibited
    text: or using our Content in retrieval-augmented generation
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.offerpad.com/llms.txt
    x-probed: https://www.offerpad.com
  train_ai:
    stance: prohibited
    text: use the Services, our Content, or any data obtained from them to develop any software, model, algorithm, or artificial intelligence system, including by training, fine-tuning, or grounding a machine learning or AI system
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Offerpad
provenance_date: '2026-11-10'
provider_name: Offerpad
provider_slug: offerpad
slug: offerpad-ai-preferences
source_date: '2026-11-10'
source_filename: offerpad-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.offerpad.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Offerpad\naid: offerpad\nurl: https://www.offerpad.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Services, our Content, or any data obtained from them to develop any software, model, algorithm,\n    or artificial intelligence system, including by training, fine-tuning, or grounding a machine learning or AI\n    system\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: prohibited\n  text: or using our Content in retrieval-augmented generation\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: spidering,\
  \ screen scraping, database scraping, or any other activity intended to obtain lists of users or\n    other information\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.offerpad.com/llms.txt\n  x-probed: https://www.offerpad.com\n"
source_yaml_url: https://artifacts.apis.io/offerpad/ai-preferences/offerpad-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from Offerpad's own page on 2026-11-10.
synthetic: false
tags:
- Real Estate
- United States
- iBuyer
- PropTech
- Property Listings
- Brokerage
- MLS
- Cash Offer
- Renovation
- Home Buying
---
