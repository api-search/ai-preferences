---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: Use any robot, spider, or other automatic device, process, or means to access the Sites for any purpose, including, but not limited to, scraping, crawling, harvesting, monitoring or copying any of the material on the Sites, except as otherwise expressly approved by Company.
  agent_onboarding:
    stance: unstated
    text: null
  agent_purchases:
    stance: unstated
    text: null
  ai_use:
    stance: conditional
    text: You may only use AI Powered Features for their intended use, in connection with the Services offered by, or through us, and in compliance with these Terms.
  signals:
    ai_txt_url: null
    aipref_header: false
    content_signals: false
    llms_txt_url: https://www.surepayroll.com/llms.txt
    x-probed: https://www.surepayroll.com
  train_ai:
    stance: prohibited
    text: To develop, train, or improve artificial intelligence, tools, or products.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: SurePayroll
provenance_date: '2026-11-10'
provider_name: SurePayroll
provider_slug: surepayroll
slug: surepayroll-ai-preferences
source_date: '2026-11-10'
source_filename: surepayroll-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.surepayroll.com/legal/terms-of-use
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SurePayroll\naid: surepayroll\nurl: https://www.surepayroll.com/legal/terms-of-use\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: To develop, train, or improve artificial intelligence, tools, or products.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: conditional\n  text: You may only use AI Powered Features for their intended use, in connection with the Services offered by,\n    or through us, and in compliance with these Terms.\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: Use any robot, spider, or other automatic\
  \ device, process, or means to access the Sites for any purpose,\n    including, but not limited to, scraping, crawling, harvesting, monitoring or copying any of the material on\n    the Sites, except as otherwise expressly approved by Company.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.surepayroll.com/llms.txt\n  x-probed: https://www.surepayroll.com\n"
source_yaml_url: https://artifacts.apis.io/surepayroll/ai-preferences/surepayroll-ai-preferences.yml
stated_fields:
- train_ai
- ai_use
- agent_actions
summary_line: 3 quoted statements, read from SurePayroll's own page on 2026-11-10.
synthetic: false
tags:
- Payroll
- Human Resources
- Small Business
- Paychex
- Cloud Services
---
