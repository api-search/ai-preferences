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
    llms_txt_url: https://www.walnut.io/llms.txt
    x-probed: https://www.walnut.io
  train_ai:
    stance: conditional
    text: Customer hereby grants to Walnut a non-exclusive, nontransferable, non-sublicensable, non-assignable (except as provided herein), worldwide, royalty-free right to access, use, copy, process, store, transmit, distribute, perform, transform, and display the Customer Data and derivatives thereof solely to the extent necessary to provide the Services and to comply with applicable laws during the applicable Subscription Term.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Walnut
provenance_date: '2026-11-10'
provider_name: Walnut
provider_slug: walnut
slug: walnut-ai-preferences
source_date: '2026-11-10'
source_filename: walnut-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.walnut.io/msa/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Walnut\naid: walnut\nurl: https://www.walnut.io/msa/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer hereby grants to Walnut a non-exclusive, nontransferable, non-sublicensable, non-assignable (except\n    as provided herein), worldwide, royalty-free right to access, use, copy, process, store, transmit, distribute,\n    perform, transform, and display the Customer Data and derivatives thereof solely to the extent necessary to\n    provide the Services and to comply with applicable laws during the applicable Subscription Term.\ntrain_genai:\n  stance: unstated\n  text: null\n\
  ai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.walnut.io/llms.txt\n  x-probed: https://www.walnut.io\n"
source_yaml_url: https://artifacts.apis.io/walnut/ai-preferences/walnut-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Walnut's own page on 2026-11-10.
synthetic: false
tags:
- Sales Demo
- Interactive Demos
- Product Demos
- Sales Enablement
- Demo Analytics
- Go-To-Market
- Webhook
- MCP
- Analytics
---
