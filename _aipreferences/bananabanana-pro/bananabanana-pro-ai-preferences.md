---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: Use automated systems (bots, scrapers) to access the Service without permission
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: allowed
    text: through the pay-per-call x402 endpoint
  ai_use:
    stance: unstated
    text: null
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: true
    llms_txt_url: https://bananabanana.pro/llms.txt
    x-probed: https://bananabanana.pro
  train_ai:
    stance: prohibited
    text: use of the samples as AI training data is not permitted.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: BananaBanana
provenance_date: '2026-11-09'
provider_name: BananaBanana
provider_slug: bananabanana-pro
slug: bananabanana-pro-ai-preferences
source_date: '2026-11-09'
source_filename: bananabanana-pro-ai-preferences.yml
source_heading: AI Preferences
source_page: https://bananabanana.pro/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: BananaBanana\naid: bananabanana-pro\nurl: https://bananabanana.pro/terms\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use of the samples as AI training data is not permitted.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n  text: Use automated systems (bots, scrapers) to access the Service without permission\nagent_purchases:\n  stance: allowed\n  text: through the pay-per-call x402 endpoint\nsignals:\n  aipref_header: false\n  content_signals: true\n\
  \  ai_txt_url: null\n  llms_txt_url: https://bananabanana.pro/llms.txt\n  x-probed: https://bananabanana.pro\n"
source_yaml_url: https://artifacts.apis.io/bananabanana-pro/ai-preferences/bananabanana-pro-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
- agent_purchases
summary_line: 3 quoted statements, read from BananaBanana's own page on 2026-11-09.
synthetic: false
tags:
- Artificial Intelligence
- Image Generation
- Video Generation
- Speech
- Crypto Payments
---
