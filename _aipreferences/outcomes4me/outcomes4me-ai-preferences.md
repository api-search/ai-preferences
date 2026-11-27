---
claim_count: 3
description: ''
doc:
  agent_actions:
    stance: prohibited
    text: In connection with your use of the Service you will not engage in or use any data mining, robots, scraping or similar data gathering or extraction methods.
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
    llms_txt_url: https://outcomes4me.com/llms.txt
    x-probed: https://outcomes4me.com
  train_ai:
    stance: prohibited
    text: use the Service Content as inputs into, prompts or to train or create language models, in whole or in part
  train_genai:
    stance: prohibited
    text: use the Service Content as inputs into, prompts or to train or create language models, in whole or in part
layer: ai_preferences
layer_version: 0.1.0
layout: ai-preferences
method: harvested
model: claude-haiku-5-5
name: Outcomes4Me
provenance_date: '2026-11-10'
provider_name: Outcomes4Me
provider_slug: outcomes4me
slug: outcomes4me-ai-preferences
source_date: '2026-11-10'
source_filename: outcomes4me-ai-preferences.yml
source_heading: AI Preferences
source_page: https://static.outcomes4me.com/termsofservice/
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\nai_preferences: 0.1.0\nprovider: Outcomes4Me\naid: outcomes4me\nurl: https://static.outcomes4me.com/termsofservice/\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrain_ai:\n  stance: prohibited\n  text: use the Service Content as inputs into, prompts or to train or create language models, in whole or in part\ntrain_genai:\n  stance: prohibited\n  text: use the Service Content as inputs into, prompts or to train or create language models, in whole or in part\nai_use:\n  stance: unstated\n  text: null\nagent_onboarding:\n  stance: unstated\n  text: null\nagent_actions:\n  stance: prohibited\n  text: In connection with your use of the Service you will not engage\
  \ in or use any data mining, robots, scraping\n    or similar data gathering or extraction methods.\nagent_purchases:\n  stance: unstated\n  text: null\nsignals:\n  aipref_header: false\n  content_signals: false\n  ai_txt_url: null\n  llms_txt_url: https://outcomes4me.com/llms.txt\n  x-probed: https://outcomes4me.com\n"
source_yaml_url: https://artifacts.apis.io/outcomes4me/ai-preferences/outcomes4me-ai-preferences.yml
stated_fields:
- train_ai
- train_genai
- agent_actions
summary_line: 3 quoted statements, read from Outcomes4Me's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Digital Health
- Healthcare
- Cancer
- Oncology
- Patient Engagement
- Real-World Data
- Clinical Trials
---
