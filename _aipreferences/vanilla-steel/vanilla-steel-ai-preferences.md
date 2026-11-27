---
claim_count: 4
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: reverse engineer, scrape, overload, or otherwise abuse the Services;
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: extracts structured RFQ data using a large language model, and stores the extracted records for review.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://vanillasteel.com
  train_ai:
    stance: prohibited
    text: Vanilla Steel does not use Customer Data to train, fine-tune, or otherwise improve any machine-learning model
  train_genai:
    stance: prohibited
    text: Vanilla Steel does not use Customer Data to train, fine-tune, or otherwise improve any machine-learning model
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Vanilla Steel
provenance_date: '2026-11-10'
provider_name: Vanilla Steel
provider_slug: vanilla-steel
slug: vanilla-steel-ai-preferences
source_date: '2026-11-10'
source_filename: vanilla-steel-ai-preferences.yml
source_heading: AI Preferences
source_page: https://vanillasteel.com/software/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Vanilla Steel\naid: vanilla-steel\nurl: https://vanillasteel.com/software/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: Vanilla Steel does not use Customer Data to train, fine-tune, or otherwise improve any machine-learning\n    model\ntrain_genai:\n  stance: prohibited\n  text: Vanilla Steel does not use Customer Data to train, fine-tune, or otherwise improve any machine-learning\n    model\nai_use:\n  stance: allowed\n  text: extracts structured RFQ data using a large language model, and stores the extracted records for review.\nagent_onboarding:\n  stance: unstated\n  text:\
  \ null\nagent_actions:\n  stance: prohibited\n  text: reverse engineer, scrape, overload, or otherwise abuse the Services;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://vanillasteel.com\n"
source_yaml_url: https://artifacts.apis.io/vanilla-steel/ai-preferences/vanilla-steel-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- ai_use
- agent_actions
summary_line: 4 quoted statements, read from Vanilla Steel's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Steel
- Metals
- Marketplace
- Trading
- B2B
- Procurement
- RFQ
- Logistics
---
