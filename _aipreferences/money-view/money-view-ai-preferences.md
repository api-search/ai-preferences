---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not introduce any trojans, viruses, any other malicious software, any bots or scrape Our Platform for any user information.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: In the course of providing certain Services, We may utilize AI systems, tools and technologies to enhance efficiency and optimize processes
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://moneyview.in:443/llms.txt
    x-probed: https://www.moneyview.in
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
name: Money View
provenance_date: '2026-11-10'
provider_name: Money View
provider_slug: money-view
slug: money-view-ai-preferences
source_date: '2026-11-10'
source_filename: money-view-ai-preferences.yml
source_heading: AI Preferences
source_page: https://moneyview.in:443/terms-and-conditions
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Money View\naid: money-view\nurl: https://moneyview.in:443/terms-and-conditions\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: In the course of providing certain Services, We may utilize AI systems, tools and technologies to enhance\n    efficiency and optimize processes\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not introduce any trojans, viruses, any other malicious software, any bots or scrape Our Platform\n    for any user information.\n\
  agent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://moneyview.in:443/llms.txt\n  x-probed: https://www.moneyview.in\n"
source_yaml_url: https://artifacts.apis.io/money-view/ai-preferences/money-view-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Money View's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Consumer
- Fintech
- Lending
- Personal Loans
- Credit
- Payments
- Insurance
- India
---
