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
    stance: conditional
    text: The AI assistant will have access to data you explicitly authorise and no other information from Fi App will flow to these AI assistants without your explicit consent.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://fi.money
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
name: Fi Money
provenance_date: '2026-11-09'
provider_name: Fi Money
provider_slug: fi-money
slug: fi-money-ai-preferences
source_date: '2026-11-09'
source_filename: fi-money-ai-preferences.yml
source_heading: AI Preferences
source_page: https://fi.money/blog/tnc
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Fi Money\naid: fi-money\nurl: https://fi.money/blog/tnc\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: The AI assistant will have access to data you explicitly authorise and no other information from Fi App\n    will flow to these AI assistants without your explicit consent.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: unstated\n  text: null\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url:\
  \ null\n  llms_txt_url: null\n  x-probed: https://fi.money\n"
source_yaml_url: https://artifacts.apis.io/fi-money/ai-preferences/fi-money-ai-preferences.yml
stated_fields:
- ai_use
summary_line: 1 quoted statement, read from Fi Money's own page on 2026-11-09.
synthetic: false
tags:
- Fintech
- Neobank
- Consumer Banking
- Personal Finance
- Money Management
- Wealth Analyzer
- Mutual Funds
- Stocks
- EPF
- Credit Cards
- Personal Loans
- Savings
- UPI
- India
- Federal Bank
- MCP
- AI Assistant
- Mobile Banking
---
