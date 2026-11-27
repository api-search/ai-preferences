---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: conditional
    text: in a manner that sends more request messages to the 9fin Service than a human can reasonably produce in the same period of time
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
    llms_txt_url: https://9fin.com/llms.txt
    x-probed: https://9fin.com
  train_ai:
    stance: prohibited
    text: use, or allow any other person to use, any of the 9fin Service, or any of 9fin’s Confidential Information, to build or train any LLMs
  train_genai:
    stance: conditional
    text: 9fin shall not, and shall not permit any third-party (including, for the avoidance of doubt, other 9fin clients) to, train any large language models
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: 9FIN
provenance_date: '2026-11-09'
provider_name: 9FIN
provider_slug: 9fin
slug: 9fin-ai-preferences
source_date: '2026-11-09'
source_filename: 9fin-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.9fin.com/terms/terms-of-use/v1.0
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: 9FIN\naid: 9fin\nurl: https://www.9fin.com/terms/terms-of-use/v1.0\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use, or allow any other person to use, any of the 9fin Service, or any of 9fin’s Confidential Information,\n    to build or train any LLMs\ntrain_genai:\n  stance: conditional\n  text: 9fin shall not, and shall not permit any third-party (including, for the avoidance of doubt, other 9fin\n    clients) to, train any large language models\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: conditional\n \
  \ text: in a manner that sends more request messages to the 9fin Service than a human can reasonably produce in\n    the same period of time\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://9fin.com/llms.txt\n  x-probed: https://9fin.com\n"
source_yaml_url: https://artifacts.apis.io/9fin/ai-preferences/9fin-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from 9FIN's own page on 2026-11-09.
synthetic: false
tags:
- Company
- Financial Services
- Fixed Income
- Credit Intelligence
- Leveraged Finance
- Private Credit
- Debt Capital Markets
- Market Data
- Artificial Intelligence
---
