---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You will not use any robot, spider, scraper, deep link or other similar automated data gathering or extraction tools, program, algorithm or methodology to access, acquire, copy or monitor the Programs or any portion thereof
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
    llms_txt_url: https://www.savvymoney.com/llms.txt
    x-probed: https://www.savvymoney.com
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
name: SavvyMoney
provenance_date: '2026-11-10'
provider_name: SavvyMoney
provider_slug: savvymoney
slug: savvymoney-ai-preferences
source_date: '2026-11-10'
source_filename: savvymoney-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.savvymoney.com/terms-of-service/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: SavvyMoney\naid: savvymoney\nurl: https://www.savvymoney.com/terms-of-service/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You will not use any robot, spider, scraper, deep link or other similar automated data gathering or extraction\n    tools, program, algorithm or methodology to access, acquire, copy or monitor the Programs or any portion thereof\nagent_purchases:\n  stance: unstated\n  text:\
  \ null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.savvymoney.com/llms.txt\n  x-probed: https://www.savvymoney.com\n"
source_yaml_url: https://artifacts.apis.io/savvymoney/ai-preferences/savvymoney-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from SavvyMoney's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Financial Services
- Credit Score
- Credit Monitoring
- Financial Wellness
- Banking
- Credit Union
- Fintech
- SSO
- Embedded Finance
- Lending
- Account Opening
---
