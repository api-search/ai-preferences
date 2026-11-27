---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: you will not use an anonymizing proxy; use any, other automatic devices, spider or manual process to copy or monitor our websites without our prior written permission;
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
    llms_txt_url: https://www.moonpay.com/llms.txt
    x-probed: https://www.moonpay.com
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
name: MoonPay
provenance_date: '2026-11-10'
provider_name: MoonPay
provider_slug: moonpay
slug: moonpay-ai-preferences
source_date: '2026-11-10'
source_filename: moonpay-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.moonpay.com/legal/terms_of_use_jersey
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: MoonPay\naid: moonpay\nurl: https://www.moonpay.com/legal/terms_of_use_jersey\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: you will not use an anonymizing proxy; use any, other automatic devices, spider or manual process to copy\n    or monitor our websites without our prior written permission;\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.moonpay.com/llms.txt\n  x-probed: https://www.moonpay.com\n"
source_yaml_url: https://artifacts.apis.io/moonpay/ai-preferences/moonpay-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from MoonPay's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Crypto Infrastructure
- Payments
- Cryptocurrency
- On-Ramp
- Off-Ramp
- Fintech
- Digital Wallet
- Blockchain
- KYC
---
