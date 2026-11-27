---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: to access, obtain, copy, monitor or republish any portion of our site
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
    llms_txt_url: null
    x-probed: https://www.ottofinance.io
  train_ai:
    stance: prohibited
    text: You shall not conduct, facilitate, authorise or permit any text or data mining or web scraping in relation to our site
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Otto Finance
provenance_date: '2026-11-10'
provider_name: Otto Finance
provider_slug: otto-finance
slug: otto-finance-ai-preferences
source_date: '2026-11-10'
source_filename: otto-finance-ai-preferences.yml
source_heading: AI Preferences
source_page: https://ottofinance.io/legal/terms
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Otto Finance\naid: otto-finance\nurl: https://ottofinance.io/legal/terms\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: You shall not conduct, facilitate, authorise or permit any text or data mining or web scraping in relation\n    to our site\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: to access, obtain, copy, monitor or republish any portion of our site\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n\
  \  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.ottofinance.io\n"
source_yaml_url: https://artifacts.apis.io/otto-finance/ai-preferences/otto-finance-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Otto Finance's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Fintech
- Wealth Management
- Automation
- Artificial Intelligence
---
