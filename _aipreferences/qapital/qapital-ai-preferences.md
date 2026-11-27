---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, scraper, deep link or other similar automated data gathering or extraction tools, program, algorithm or methodology to access, acquire, copy or monitor the Qapital Service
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
    llms_txt_url: https://www.qapital.com/llms.txt
    x-probed: https://www.qapital.com
  train_ai:
    stance: prohibited
    text: You may not use the Qapital Services to train AI models
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Qapital
provenance_date: '2026-11-10'
provider_name: Qapital
provider_slug: qapital
slug: qapital-ai-preferences
source_date: '2026-11-10'
source_filename: qapital-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.qapital.com/terms/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Qapital\naid: qapital\nurl: https://www.qapital.com/terms/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  truncated: true\ntrain_ai:\n  stance: prohibited\n  text: You may not use the Qapital Services to train AI models\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, scraper, deep link or other similar automated data gathering or extraction tools,\n    program, algorithm or methodology to access, acquire, copy or monitor the Qapital Service\nagent_purchases:\n\
  \  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.qapital.com/llms.txt\n  x-probed: https://www.qapital.com\n"
source_yaml_url: https://artifacts.apis.io/qapital/ai-preferences/qapital-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Qapital's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Personal Finance
- Savings
- Banking
- Investing
- Budgeting
- Fintech
- Consumer Applications
- Behavioral Economics
- Mobile Banking
---
