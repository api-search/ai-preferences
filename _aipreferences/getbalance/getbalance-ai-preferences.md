---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: conditional
    text: You may not use or launch any automated system, including without limitation, “robots,” “spiders,” “offline readers,” or similar tools, that accesses the Website in a manner that sends more request messages to the Website’s servers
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
    llms_txt_url: https://www.getbalance.com/llms.txt
    x-probed: https://www.getbalance.com
  train_ai:
    stance: prohibited
    text: You may not modify the materials at the Website in any way or reproduce or publicly display, perform or distribute or otherwise use them for any public or commercial purpose, including, for clarity, any machine learning / artificial intelligence model training or other similar purposes.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Balance
provenance_date: '2026-11-09'
provider_name: Balance
provider_slug: getbalance
slug: getbalance-ai-preferences
source_date: '2026-11-09'
source_filename: getbalance-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.getbalance.com/legal/balance-website-terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Balance\naid: getbalance\nurl: https://www.getbalance.com/legal/balance-website-terms/\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You may not modify the materials at the Website in any way or reproduce or publicly display, perform or\n    distribute or otherwise use them for any public or commercial purpose, including, for clarity, any machine learning\n    / artificial intelligence model training or other similar purposes.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n\
  \  stance: conditional\n  text: You may not use or launch any automated system, including without limitation, “robots,” “spiders,” “offline\n    readers,” or similar tools, that accesses the Website in a manner that sends more request messages to the Website’s\n    servers\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.getbalance.com/llms.txt\n  x-probed: https://www.getbalance.com\n"
source_yaml_url: https://artifacts.apis.io/getbalance/ai-preferences/getbalance-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Balance's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Payments
- B2B Payments
- Trade Credit
- Buy Now Pay Later
- Accounts Receivable
- Financial Infrastructure
- Fintech
- Order-to-Cash
- Embedded Finance
- Marketplace
---
