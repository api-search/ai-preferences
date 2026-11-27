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
    llms_txt_url: https://www.fin.tech/llms.txt
    x-probed: https://www.fin.tech
  train_ai:
    stance: conditional
    text: (b) solely on a de-identified basis, to further develop, improve, train, and fine-tune the Services and Fin's related technology, algorithms, and models.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Fin
provenance_date: '2026-11-09'
provider_name: Fin
provider_slug: fin-tech
slug: fin-tech-ai-preferences
source_date: '2026-11-09'
source_filename: fin-tech-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.fin.tech/tos
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fin\naid: fin-tech\nurl: https://www.fin.tech/tos\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: (b) solely on a de-identified basis, to further develop, improve, train, and fine-tune the Services and\n    Fin's related technology, algorithms, and models.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url:\
  \ https://www.fin.tech/llms.txt\n  x-probed: https://www.fin.tech\n"
source_yaml_url: https://artifacts.apis.io/fin-tech/ai-preferences/fin-tech-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Fin's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Cryptocurrency
- Payments
- Stablecoins
- Banking
- Cross-Border Payments
- Settlement
- Fintech
---
