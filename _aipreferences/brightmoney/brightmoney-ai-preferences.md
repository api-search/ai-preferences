---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You may not without our prior written permission use any computer code, data mining software, "robot," "bot," "spider," "scraper," or other automatic device
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: allowed
    text: We use your recent transaction data to build the most accurate AI plan for budgeting and debt-payoff.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: null
    x-probed: https://brightmoney.co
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
name: Brightmoney
provenance_date: '2026-11-09'
provider_name: Brightmoney
provider_slug: brightmoney
slug: brightmoney-ai-preferences
source_date: '2026-11-09'
source_filename: brightmoney-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.brightmoney.co/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Brightmoney\naid: brightmoney\nurl: https://www.brightmoney.co/legal/terms-of-use\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: allowed\n  text: We use your recent transaction data to build the most accurate AI plan for budgeting and debt-payoff.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You may not without our prior written permission use any computer code, data mining software, \"robot,\" \"bot,\"\n    \"spider,\" \"scraper,\" or other\
  \ automatic device\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://brightmoney.co\n"
source_yaml_url: https://artifacts.apis.io/brightmoney/ai-preferences/brightmoney-ai-preferences.yml
stated_fields:
- ai_use
- agent_actions
summary_line: 2 quoted statements, read from Brightmoney's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Financial Services
- Fintech
- Consumer Finance
- Credit Building
- Debt Management
- Lending
- Personal Finance
- Artificial Intelligence
---
