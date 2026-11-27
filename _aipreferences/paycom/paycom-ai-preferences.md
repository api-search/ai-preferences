---
claim_count: 1
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: You are prohibited from using any automated system or software to extract or scrape data from the websites or other interfaces through which we make our Site available, unless authorized in writing by Paycom.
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
    llms_txt_url: https://www.paycom.com/llms.txt
    x-probed: https://www.paycom.com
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
name: Paycom
provenance_date: '2026-11-10'
provider_name: Paycom
provider_slug: paycom
slug: paycom-ai-preferences
source_date: '2026-11-10'
source_filename: paycom-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.paycom.com/terms-of-use/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Paycom\naid: paycom\nurl: https://www.paycom.com/terms-of-use/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: unstated\n  text: null\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: You are prohibited from using any automated system or software to extract or scrape data from the websites\n    or other interfaces through which we make our Site available, unless authorized in writing by Paycom.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header:\
  \ false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://www.paycom.com/llms.txt\n  x-probed: https://www.paycom.com\n"
source_yaml_url: https://artifacts.apis.io/paycom/ai-preferences/paycom-ai-preferences.yml
stated_fields:
- agent_actions
summary_line: 1 quoted statement, read from Paycom's own page on 2026-11-10.
synthetic: false
tags:
- Human Resources
- Payroll
- HCM
- Software-as-a-Service
- Cloud
---
