---
claim_count: 2
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: 'we expressly prohibit: (y) any downloading, copying, or other use of the Site for the benefit of any third party; and (z) any use of data mining, robots, data gathering and extraction tools whether automatic or manual'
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
    x-probed: https://www.carters.com
  train_ai:
    stance: prohibited
    text: any use of data mining, robots, data gathering and extraction tools whether automatic or manual, or other means not purposely made available by us, including to develop or improve any software program, algorithm, or machine learning or artificial intelligence model.
  train_genai:
    stance: unstated
    text: null
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Carter's
provenance_date: '2026-11-09'
provider_name: Carter's
provider_slug: carter
slug: carter-ai-preferences
source_date: '2026-11-09'
source_filename: carter-ai-preferences.yml
source_heading: AI Preferences
source_page: https://www.carters.com/terms-and-conditions?sig_h=false
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Carter's\naid: carter\nurl: https://www.carters.com/terms-and-conditions?sig_h=false\nsource_date: '2026-11-09'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-09'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: any use of data mining, robots, data gathering and extraction tools whether automatic or manual, or other\n    means not purposely made available by us, including to develop or improve any software program, algorithm, or\n    machine learning or artificial intelligence model.\ntrain_genai:\n  stance: unstated\n  text: null\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n\
  \  text: 'we expressly prohibit: (y) any downloading, copying, or other use of the Site for the benefit of any third\n    party; and (z) any use of data mining, robots, data gathering and extraction tools whether automatic or manual'\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: null\n  x-probed: https://www.carters.com\n"
source_yaml_url: https://artifacts.apis.io/carter/ai-preferences/carter-ai-preferences.yml
stated_fields:
- train_ai
- agent_actions
summary_line: 2 quoted statements, read from Carter's's own page on 2026-11-09.
synthetic: false
tags:
- Retail
- Children
- Apparel
- Fortune 1000
- E-Commerce
---
