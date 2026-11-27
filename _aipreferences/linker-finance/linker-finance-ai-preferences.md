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
    llms_txt_url: https://www.linkerfinance.com/llms.txt
    x-probed: https://linkerfinance.com
  train_ai:
    stance: conditional
    text: Customer grants Linker Finance a nonexclusive right to process Customer Data solely to provide and support the Services
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Linker Finance
provenance_date: '2026-11-09'
provider_name: Linker Finance
provider_slug: linker-finance
slug: linker-finance-ai-preferences
source_date: '2026-11-09'
source_filename: linker-finance-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.linkerfinance.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Linker Finance\naid: linker-finance\nurl: https://www.linkerfinance.com/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: conditional\n  text: Customer grants Linker Finance a nonexclusive right to process Customer Data solely to provide and support\n    the Services\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n\
  \  llms_txt_url: https://www.linkerfinance.com/llms.txt\n  x-probed: https://linkerfinance.com\n"
source_yaml_url: https://artifacts.apis.io/linker-finance/ai-preferences/linker-finance-ai-preferences.yml
stated_fields:
- train_ai
summary_line: 1 quoted statement, read from Linker Finance's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Financial Services
- Banking
- Digital Banking
- Community Banking
- Commercial Banking
- Account Opening
- Onboarding
- KYC
- KYB
- AML
- Fraud Prevention
- Treasury Management
- CRM
- Fintech
- Software-as-a-Service
---
